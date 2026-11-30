# Exploring AI CPU-Inferencing with Azure Cobalt 100

## AI CPU Benchmarking on Azure Cobalt 100

A tool repository for my [Exploring AI CPU-Inferencing with Azure Cobalt 100](https://thomasvanlaere.com/posts/2025/10/exploring-ai-cpu-inferencing-with-azure-cobalt-100/) blog post. It benchmarks AI/LLM models (phi-4, etc.) on Azure VM SKUs using **llama.cpp** for CPU-only inferencing.

> [!NOTE]
>
> Looking back at this, I probably should have used Ansible over `az vm run-command` — both CI workflows now run `ansible/benchmark.yml` from the pipeline runner against each VM over SSH.

There's both a **GitHub Actions workflow** and an **Azure DevOps pipeline** in there if you want to orchestrate the whole thing end-to-end. If you'd rather just grab the individual scripts in the `scripts/` folder and run them by hand, that works just fine too.

## Table of contents

- [Architecture overview](#architecture-overview)
- [Repository structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Quick start](#quick-start)
- [Subscription quota](#subscription-quota)
- [Model selection](#model-selection)
- [Model caching](#model-caching)
- [Sequential vs parallel](#sequential-vs-parallel)
- [Local / manual deployment](#local--manual-deployment)
- [Azure Pipelines setup](#azure-pipelines-setup)
- [Benchmark output](#benchmark-output)
- [Links](#links)

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│  GitHub Actions / Azure Pipelines                   │
│                                                     │
│  1. Pre-flight  (resolve VM names from SKUs)        │
│  2. Upload Model (optional – blob cache)            │
│  3. Deploy VMs  (Bicep + AVM + deployment stack)    │
│  4. Benchmark   (single Ansible run, all VMs)       │
│  5. Cleanup     (delete deployment stack)           │
└─────────────────────────────────────────────────────┘
           │                      │
           ▼                      ▼
  ┌─────────────────┐   ┌────────────────────────┐
  │  Azure          │   │  Azure Blob Storage    │
  │  Resource Group │   │  (model cache, opt.)   │
  │  ┌───────────┐  │   │  model-cache/          │
  │  │ VNet/Snet │  │   │  └ <model>.gguf        │
  │  └───────────┘  │   └────────────────────────┘
  │  ┌───────────┐  │
  │  │    LB     │──┼── public IP, NAT :5000x → SSH
  │  └─────┬─────┘  │
  │        │        │
  │  ┌─────▼─────┐  │
  │  │ bm-d2ps.. │──┼── cloud-init: llama.cpp + HF CLI
  │  │ bm-d4ps.. │  │
  │  │ bm-d8ps.. │  │   Ansible (SSH via LB NAT)
  │  │ bm-d16ps. │  │   runs benchmark.sh → captures output
  │  └───────────┘  │
  └─────────────────┘
```

**Key design choices:**

| Decision | Choice | Reason |
|---|---|---|
| Execution method | Ansible over SSH | Runner acts as control node; SSH via LB NAT rules; captured output |
| Cloud-init vs Ansible | Cloud-init for provisioning, Ansible for benchmark orchestration | Cloud-init handles first boot; the ephemeral runner is the control node |
| Inference engine | llama.cpp (built from source) | Native ARM/SVE optimisations for Cobalt 100 |
| Model format | GGUF (4-bit quantised) | CPU-friendly quantisation; size varies by model |
| Sequential toggle | Ansible `serial` (via `BENCHMARK_SERIAL`) | Avoids Hugging Face download throttling |
| Model caching | Azure Blob Storage (azcopy) | Reuse model across VMs; avoids repeated HF downloads |
| Scripts | Bash only | Simple, portable, no extra runtime |

---

## Repository Structure

```
.
├── bicep/
│   ├── main.bicep          # Bicep template (resourceGroup scope, AVM modules)
│   ├── main.bicepparam     # Default parameter values
│   └── assets/
│       └── cloud-init.yaml # Cloud-init: install llama.cpp, HF CLI, azcopy
├── ansible/
│   ├── ansible.cfg         # SSH keepalives (LB idle timeout), no host key checks
│   └── benchmark.yml       # Playbook: wait for cloud-init, run benchmark.sh, fetch results
├── scripts/
│   ├── benchmark.sh        # Benchmark runner (executed ON the VM)
│   ├── build-ansible-inventory.sh # Resolve LB public IP + SSH NAT ports into an inventory
│   ├── setup-github-oidc.sh # Create Entra app + GitHub Actions OIDC trust
│   ├── setup-azure-devops.sh # Configure the Azure DevOps variable group
│   ├── run-benchmarks.sh   # Legacy Run Command orchestration for manual use
│   └── upload-model.sh     # Pre-upload GGUF model to Azure Blob Storage
├── .devcontainer
│   └── devcontainer.json   # Dev container configuration
├── .github/workflows/
│   └── benchmark.yml       # GitHub Actions workflow
├── .pipelines
│   └── azure-pipelines.yml # Azure Pipelines workflow
└── README.md
```

---

## Prerequisites

| Tool | Version | Purpose |
|---|---|---|
| Azure CLI | ≥ 2.60 | Deploy & manage resources |
| Bicep CLI | ≥ 0.28 | Compile Bicep templates |
| Ansible (ansible-core) | 2.21.3 (CI and devcontainer) | Run the benchmark playbook over SSH |
| `huggingface-hub` | ≥ 0.22 | Download models from HF |
| AzCopy | v10 | Transfer model to/from Blob Storage |
| jq | any | Parse JSON in shell scripts |

---

## Quick Start

### 1. Create the Azure workload identity (one-time)

The GitHub Actions workflow uses Microsoft Entra workload identity federation,
not a client secret. After installing Azure CLI and `jq`, sign in from a
trusted local machine and run:

```bash
az login

bash scripts/setup-github-oidc.sh \
  --app-name ai-cpu-benchmark-github \
  --owner ThomVanL \
  --repo blog-2025-10-exploring-ai-cpu-inferencing-with-azure-cobalt-100 \
  --branch main
```

The script creates an Entra app registration, its service principal, a
federated credential for the selected GitHub branch, and a `Contributor`
assignment at the current subscription scope. Pass `--scope
/subscriptions/SUBSCRIPTION_ID/resourceGroups/RESOURCE_GROUP` to reduce the
scope when the resource group already exists. Pass `--subject` for an
environment, pull request, tag, or other GitHub OIDC subject pattern.

The default subscription-level role is needed by this workflow because it can
create the resource group. Use a narrower resource-group scope when the
resource group is created separately and the workflow no longer needs
subscription-level access. Review the role and scope before confirming the
assignment.

### 2. Configure secrets (GitHub)

In **Settings → Secrets and variables → Actions**, add:

| Secret | Description |
|---|---|
| `AZURE_CLIENT_ID` | Service principal / Managed Identity client ID |
| `AZURE_TENANT_ID` | Azure AD tenant ID |
| `AZURE_SUBSCRIPTION_ID` | Target subscription ID |
| `SSH_PUBLIC_KEY` | RSA public key (`ssh-keygen -t rsa -b 4096`) provisioned on the VMs |
| `SSH_PRIVATE_KEY` | Matching RSA private key – used by Ansible to SSH into the VMs |
| `HF_TOKEN` | Hugging Face access token (read) |
| `HF_USERNAME` | Hugging Face username |
| `STORAGE_ACCOUNT_NAME` | *(Optional)* Azure Storage Account for model caching (VMs authenticate with a managed identity; no SAS token needed) |

### 3. Run the workflow

1. Go to **Actions → AI CPU Benchmark → Run workflow**
2. Fill in the parameters (resource group, location, SKUs, model, etc.)
3. Click **Run workflow**

### 4. View results

- Logs are printed live in the **Benchmark all VMs** job
- Results are uploaded as a workflow artifact (`benchmark-results`)
- Each VM produces a `<vm-name>.txt` file; a `summary.txt` aggregates JSON output

---

## Subscription Quota

> [!NOTE]
>
> ARM64 / Cobalt 100 SKUs (Standard_D*ps_v6) use a separate quota family (`standardDPSv6Family`). Default quotas are often **0** in new subscriptions.

Check and request quota increases:

```bash
# Check current quota for ARM64 Dps_v6 family
az vm list-usage --location eastus --query "[?name.localizedValue=='Standard Dpsv6 Family vCPUs']" --output table
```

Maximum vCPUs across all SKUs:

| SKU | vCPUs |
|---|---|
| Standard_D2ps_v6 | 2 |
| Standard_D4ps_v6 | 4 |
| Standard_D8ps_v6 | 8 |
| Standard_D16ps_v6 | 16 |
| Standard_D32ps_v6 | 32 |

Deploying all 4 default SKUs simultaneously: **30 vCPUs**.
The Bicep template uses `@batchSize(1)` to deploy one VM at a time, so peak
usage is the largest SKU's vCPU count (16 for the default list).

---

## Model Selection

Default model: **unsloth/gemma-4-E4B-it-qat-GGUF** – `gemma-4-E4B-it-qat-UD-Q4_K_XL.gguf` (~4.2 GB)

Other options:

| Model | Repo | File | Size (Q4) |
|---|---|---|---|
| Gemma 4 E4B IT QAT | `unsloth/gemma-4-E4B-it-qat-GGUF` | `gemma-4-E4B-it-qat-UD-Q4_K_XL.gguf` | ~4.2 GB |
| Meta-Llama-3-8B-Instruct | `QuantFactory/Meta-Llama-3-8B-Instruct-GGUF` | `Meta-Llama-3-8B-Instruct.Q4_0.gguf` | ~4 GB |

Use the model cache (Blob Storage) for models > 5 GB to avoid HF throttling.

---

## Model Caching

To avoid re-downloading a large model from Hugging Face for every VM:

1. Create an Azure Storage Account with a blob container (`model-cache`)
2. Set the `STORAGE_ACCOUNT_NAME` secret. The VMs read the cache with a
   user-assigned managed identity (Storage Blob Data Reader), so no SAS token
   is needed.
3. Set `upload_model_first` to `true` when running the workflow.
4. The upload job downloads the model from Hugging Face on the runner and
   copies it to blob storage before the VMs are deployed. Each VM restores the
   model from the cache and falls back to Hugging Face on a cache miss; VMs
   never upload to the cache.

```bash
# Manual upload
export HF_TOKEN="hf_..."
export HF_USERNAME="your-username"

./scripts/upload-model.sh \
  --storage-account  mystorageaccount \
  --container        model-cache \
  --model-id         <owner/repo-gguf> \
  --model-filename   <model-Q4_K_M.gguf> \
  --sas-token        "sv=2022-..."
```

---

## Sequential vs Parallel

The Ansible playbook batches VMs with `serial`, controlled by the `BENCHMARK_SERIAL`
environment variable (the workflow sets it to `1`):

| Mode | When to use |
|---|---|
| `BENCHMARK_SERIAL=1` (default) | No blob cache; limited HF bandwidth; want predictable quota usage |
| `BENCHMARK_SERIAL=100%` (all VMs at once) | Blob cache enabled; fast benchmarks; want shorter total wall time |

---

## Local / Manual Deployment

```bash
# 1. Login
az login
az account set --subscription <id>

# 2. Create resource group
az group create --name rg-ai-benchmark --location eastus

# 3. Deploy Bicep as a deployment stack (same stack name as CI, so step 5 can delete it)
az stack group create \
  --name                 benchmark-stack \
  --resource-group       rg-ai-benchmark \
  --template-file        bicep/main.bicep \
  --parameters           bicep/main.bicepparam \
  --parameters           sshPublicKey="$(cat ~/.ssh/id_rsa.pub)" \
                         modelId="<owner/repo-gguf>" \
  --action-on-unmanage   deleteResources \
  --deny-settings-mode   none \
  --yes

# 4. Run benchmarks with Ansible
chmod +x scripts/*.sh
export HF_TOKEN="hf_..."
export HF_USERNAME="your-username"
export MODEL_ID="<owner/repo-gguf>"
export MODEL_FILENAME="<model-Q4_K_M.gguf>"

./scripts/build-ansible-inventory.sh \
  --resource-group rg-ai-benchmark \
  --vm-names       "bm-d2ps-v6 bm-d4ps-v6" \
  --private-key    ~/.ssh/id_rsa \
  --inventory-file ./inventory.ini

ANSIBLE_CONFIG=ansible/ansible.cfg ansible-playbook \
  --inventory ./inventory.ini \
  ansible/benchmark.yml
```

The playbook keeps a durable log at `/var/tmp/ai-cpu-benchmark.log` on each VM
and collects it even when a benchmark exceeds `BENCHMARK_TIMEOUT` (14,400
seconds by default). This preserves completed CSV rows as partial results
instead of producing an empty result file. Set `BENCHMARK_TIMEOUT` to a value
that fits within the surrounding CI job timeout. GitHub Actions sizes
`BENCHMARK_TIMEOUT` from the VM count so serial runs finish before the 8-hour
job timeout. If the batched benchmark fails after the single-stream sweep,
the script still emits the structured JSON summary and records the batched
error so Ansible can save the partial result artifact.

```bash
# 5. Cleanup (delete deployment stack and all managed resources)
az stack group delete \
  --name           benchmark-stack \
  --resource-group rg-ai-benchmark \
  --action-on-unmanage deleteResources \
  --yes
```

---

## Azure Pipelines Setup

1. Create an Azure DevOps service connection with permission to deploy to the
  target subscription. Then configure the variable group automatically:

   ```bash
   SSH_PUBLIC_KEY_FILE="$HOME/.ssh/benchmark_key.pub"
   SSH_PRIVATE_KEY_FILE="$HOME/.ssh/benchmark_key"
   HF_TOKEN=hf_... HF_USERNAME=your-user \
   bash scripts/setup-azure-devops.sh \
     --organization https://dev.azure.com/ORG \
     --project PROJECT \
     --service-connection SERVICE_CONNECTION_NAME \
     --ssh-public-key "$SSH_PUBLIC_KEY_FILE" \
     --ssh-private-key "$SSH_PRIVATE_KEY_FILE"
   ```

   The script creates `ai-benchmark-secrets`, or updates it when
   `--allow-existing-group` is supplied. It validates the service connection,
   reads the SSH keys from disk, and never prints secret values. For a newly
   created group, explicitly authorize the intended Azure Pipeline to use
   `ai-benchmark-secrets` in **Pipelines → Library → Variable groups**; the
   setup script deliberately does not authorize the group for every pipeline.
2. Alternatively, create a **Variable group** named `ai-benchmark-secrets` with
  `AZURE_SERVICE_CONNECTION`, `SSH_PUBLIC_KEY`, matching `SSH_PRIVATE_KEY`,
  `HF_TOKEN`, and `HF_USERNAME`. Add `STORAGE_ACCOUNT_NAME` when using the
  blob model cache.
3. Import `.pipelines/azure-pipelines.yml` as a new pipeline.
4. Run the pipeline and fill in the parameters. For a smoke run, use one small
  Cobalt SKU, `benchmarkRepetitions=1`, `benchmarkIncludeMixed=false`, one
  thread count, and small batched prompt/generation values.
5. Ensure the Microsoft-hosted agent can reach the load balancer's public SSH
  endpoint. The pipeline publishes the `benchmark-results` build artifact, then
  cleans up the deployment when `cleanupAfter` is enabled. The generated
  inventory is kept on the ephemeral agent only and is not published because
  it contains the live SSH endpoint.

---

## Benchmark Output

Each VM produces structured output captured by the Ansible playbook:

```
────────────────────────────────────────────────────────────────
[2025-10-15T12:00:00Z] === AI CPU Benchmark – System Information ===
[2025-10-15T12:00:00Z] Hostname   : bm-d8ps-v6
[2025-10-15T12:00:00Z] vCPUs      : 8
[2025-10-15T12:00:00Z] CPU model  : Neoverse-N2
...
────────────────────────────────────────────────────────────────
[2025-10-15T12:30:00Z] === Benchmark Results ===
model,size,params,backend,ngl,n_batch,n_ubatch,type_k,type_v,n_threads,test,t/s
<model-Q4_K_M.gguf>,X.XX GiB,...,CPU,0,2048,512,f16,f16,1,pp512,42.50
<model-Q4_K_M.gguf>,X.XX GiB,...,CPU,0,2048,512,f16,f16,2,pp512,82.10
<model-Q4_K_M.gguf>,X.XX GiB,...,CPU,0,2048,512,f16,f16,4,pp512,155.30
<model-Q4_K_M.gguf>,X.XX GiB,...,CPU,0,2048,512,f16,f16,8,pp512,287.90
...
BENCHMARK_JSON_START
{
  "hostname": "bm-d8ps-v6",
  "vcpus": 8,
  "arch": "aarch64",
  "model_id": "<owner/repo-gguf>",
  "results": [...]
}
BENCHMARK_JSON_END
```

The JSON summary includes both `llama_bench` and `llama_batched_bench` results;
if the batched phase fails, `llama_batched_bench_error` explains why while
completed single-stream results remain available. Results are aggregated in
`benchmark-results/summary.txt`.
The benchmark tunables use the following workflow defaults:

| Setting | Environment variable / workflow input | Default |
|---|---|---:|
| Single-stream thread sweep | `THREAD_COUNTS` / `benchmark_thread_counts` | `1 2 4 8 16` |
| Timed repetitions per single-stream case | `BENCHMARK_REPETITIONS` / `benchmark_repetitions` | 5 |
| Include mixed `pp256+tg1024` case | `BENCHMARK_INCLUDE_MIXED` / `benchmark_include_mixed` | `true` |
| Single-stream generation tokens (`tg`) | `BENCHMARK_TOKENS` / `benchmark_tokens` | 128 |
| Single-stream prompt-processing tokens (`pp`) | `BENCHMARK_PROMPT` / `benchmark_prompt` | 512 |
| Parallel sequences (`npl`) for batched-bench | `BATCHED_PARALLEL` / `batched_parallel` | `1 2 4` |
| Token batch size per forward pass (`n_batch`) | `BATCHED_BATCH_SIZE` / `batched_batch_size` | 128 |
| Prompt tokens per sequence (`npp`) | `BATCHED_PROMPT_TOKENS` / `batched_prompt_tokens` | 128 |
| Generation tokens per sequence (`ntg`) | `BATCHED_GENERATION_TOKENS` / `batched_generation_tokens` | 128 |

The Ansible path used by both CI workflows accepts these environment variables;
the legacy Azure Run Command script remains available for manual use. The
original Run Command-based workflow is preserved on the [`vm-run-command`](https://github.com/ThomVanL/blog-2025-10-exploring-ai-cpu-inferencing-with-azure-cobalt-100/tree/vm-run-command)
branch for reference or users who specifically need that execution model. The
GitHub Actions workflow exposes the settings as manual dispatch inputs, while
Azure Pipelines exposes them as pipeline parameters.
`BATCHED_PARALLEL` is entered as space-separated values and converted to the
comma-separated `-npl` form expected by `llama-batched-bench`.
The blog's full D64ps_v6 example also exercises `npl` values 8 and 16; add
`8 16` to this input when reproducing that sweep.
For a faster smoke run, dispatch the workflow with
`benchmark_thread_counts=16`, `benchmark_repetitions=1`, and
`benchmark_include_mixed=false`. This skips the long mixed workload and runs
only the selected single-stream case before the batched phase. To shorten the
batched phase as well, use `batched_parallel=1`,
`batched_prompt_tokens=32`, and `batched_generation_tokens=32`.

---

## Links

- [Exploring AI CPU-Inferencing with Azure Cobalt 100](https://thomasvanlaere.com/posts/2025/10/exploring-ai-cpu-inferencing-with-azure-cobalt-100/) – blog post this repository accompanies
- [llama.cpp](https://github.com/ggerganov/llama.cpp) – inference engine used for benchmarking
- [unsloth/gemma-4-E4B-it-qat-GGUF](https://huggingface.co/unsloth/gemma-4-E4B-it-qat-GGUF) – default benchmark model on Hugging Face
- [Standard Dpsv6 series](https://learn.microsoft.com/azure/virtual-machines/dpsv6-series) – Azure Cobalt 100 VM SKU documentation
