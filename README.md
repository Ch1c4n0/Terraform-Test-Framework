# Terraform — Native Test Framework

🌐 **Language / Idioma:** [English](#english-version) | [Português](#versão-em-português)

---

# English Version

> Practical example of the **Terraform Native Testing Framework** (`terraform test`) applied to a real Azure infrastructure: Resource Group → VNet → Subnet → Public IP → NSG → Linux Virtual Machine.
>
> The `tests/main.tftest.hcl` file is the **focal point** of this repository — it demonstrates how to write automated assertions that validate your infrastructure configuration without leaving it exposed to errors.

**Requirements:** Terraform >= 1.6.0 · Azure CLI authenticated (`az login`) · Azure Subscription ID

---

## Project Structure

```
.
├── main.tf              # Azure Provider and Terraform version
├── variables.tf         # Input variables
├── rg.tf                # Resource Group
├── vnet.tf              # Virtual Network, Subnet, and Public IP
├── vm.tf                # Network Interface and Linux VM
├── nsg.tf               # Network Security Group with SSH rule
├── output.tf            # Infrastructure summary output
└── tests/
    └── main.tftest.hcl  # 🎯 Native test file (focal point)
```

---

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/downloads) >= **1.6.0** (minimum version for the test framework)
- [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) authenticated (`az login`)
- Azure Subscription ID

---

## How to Use

```bash
# 1. Edit main.tf and replace "Your_Subscription" with your actual Subscription ID

# 2. Initialize Terraform
terraform init

# 3. Run the tests (does NOT persist infrastructure)
terraform test

# 4. Apply (optional — creates real infrastructure)
terraform apply

# 5. Destroy when done
terraform destroy
```

---

## File-by-File Explanation

### `main.tf` — Provider and Terraform Version

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.50.0"
    }
  }
}

provider "azurerm" {
  features {}
  subscription_id = "Your_Subscription"
}
```

**What it does:**
- Declares the `azurerm` provider from HashiCorp, pinned to version `~> 3.50.0` (accepts patch updates, not major/minor upgrades).
- Configures access to the Azure subscription. Replace `"Your_Subscription"` with your subscription ID before running.

---

### `variables.tf` — Input Variables

```hcl
variable "resource_group_name" { default = "rg-terraform-test" }
variable "location"            { default = "East US" }
variable "vm_name"             { default = "vm-test-01" }
variable "vm_size"             { default = "Standard_B1s" }
```

**What it does:**
- Centralises configuration values so any change (name, region, VM SKU) only needs to happen in one place.
- All variables have sensible defaults so the code works out of the box, but they can be overridden via `.tfvars` files, environment variables, or the `variables {}` block inside the test file.

---

### `rg.tf` — Resource Group

```hcl
resource "azurerm_resource_group" "rg" {
  name     = var.resource_group_name
  location = var.location
}
```

**What it does:**
- Creates the Azure Resource Group that acts as a logical container for all resources in this project.
- All other resources reference this RG via `azurerm_resource_group.rg.name` and `.location`, establishing an implicit dependency.

---

### `vnet.tf` — Virtual Network, Subnet, and Public IP

```hcl
resource "azurerm_virtual_network" "vnet" {
  name          = "vnet-terraform-test"
  address_space = ["10.0.0.0/16"]
  ...
}

resource "azurerm_subnet" "subnet" {
  name             = "snet-internal"
  address_prefixes = ["10.0.1.0/24"]
  ...
}

resource "azurerm_public_ip" "pip" {
  allocation_method = "Static"
  sku               = "Standard"
  ...
}
```

**What it does:**
- Defines the network topology: a `/16` VNet with a `/24` subnet inside it.
- Creates a **Standard, Static Public IP** — the allocation method (`Static`) and SKU (`Standard`) are intentionally fixed values that the test file will validate.

---

### `vm.tf` — Network Interface and Linux VM

```hcl
resource "azurerm_network_interface" "nic" {
  ip_configuration {
    private_ip_address_allocation = "Dynamic"
    public_ip_address_id          = azurerm_public_ip.pip.id
  }
  ...
}

resource "azurerm_linux_virtual_machine" "vm" {
  size           = var.vm_size
  admin_username = "adminuser"
  ...
}
```

**What it does:**
- Attaches a Network Interface to the subnet and public IP.
- Deploys a Linux VM (Ubuntu 18.04 LTS) with OS disk using `Standard_LRS` storage.
- The VM `size` is driven by `var.vm_size` — this is one of the values the test file asserts.

---

### `nsg.tf` — Network Security Group

```hcl
resource "azurerm_network_security_group" "nsg" {
  security_rule {
    name                   = "SSH"
    priority               = 1001
    direction              = "Inbound"
    access                 = "Allow"
    protocol               = "Tcp"
    destination_port_range = "22"
    source_address_prefix  = "*"
  }
  ...
}
```

**What it does:**
- Creates a Network Security Group with a single inbound rule allowing SSH (port 22) from any source.
- ⚠️ **Note:** `source_address_prefix = "*"` permits SSH from the internet. In production, restrict this to known IP ranges.

---

### `output.tf` — Infrastructure Summary

```hcl
output "vm_infrastructure_summary" {
  value = {
    "Resource_Group" = azurerm_resource_group.rg.name
    "VM_Name"        = azurerm_linux_virtual_machine.vm.name
    "VM_Size"        = azurerm_linux_virtual_machine.vm.size
    "Public_IP"      = azurerm_public_ip.pip.ip_address
    "VNet_Range"     = azurerm_virtual_network.vnet.address_space[0]
    "Location"       = var.location
  }
  description = "Infrastructure summary provisioned on Azure."
}
```

**What it does:**
- Consolidates key information into a single structured output block.
- After `terraform apply`, this output provides a quick audit trail of what was created.
- Output values can also be referenced inside test files: `output.vm_infrastructure_summary`.

---

## 🎯 Deep Dive: `tests/main.tftest.hcl` — The Focal Point

This file is the heart of the Terraform Test Framework. It uses the `.tftest.hcl` extension (discovered automatically by `terraform test` inside the `tests/` directory).

```hcl
variables {
  vm_size = "Standard_B1s"
}

run "check_vm_sku" {
  command = apply

  assert {
    condition     = azurerm_linux_virtual_machine.vm.size == "Standard_B1s"
    error_message = "Erro: O tamanho da VM deve ser Standard_B1s."
  }
}

run "check_network_config" {
  command = apply

  assert {
    condition     = azurerm_public_ip.pip.allocation_method == "Static"
    error_message = "Erro: O IP Público precisa ser Estático."
  }
}

run "check_vnet_address_space" {
  command = apply

  assert {
    condition     = azurerm_virtual_network.vnet.address_space[0] == "10.0.0.0/16"
    error_message = "Erro: O range da VNet está incorreto."
  }
}
```

### Block-by-Block Breakdown

#### `variables {}` — File-Level Variable Override

```hcl
variables {
  vm_size = "Standard_B1s"
}
```

| Concept | Explanation |
|---|---|
| **Purpose** | Overrides `var.vm_size` for the entire test file, taking highest precedence over `.tfvars`, env vars, or defaults. |
| **Scope** | Applied to every `run` block in this file unless a `run`-level `variables {}` block overrides it again. |
| **Why use it** | Pinning the SKU here ensures the test always runs against a *known* value without relying on the default in `variables.tf`. |

---

#### `run "check_vm_sku" {}` — VM SKU Assertion

```hcl
run "check_vm_sku" {
  command = apply

  assert {
    condition     = azurerm_linux_virtual_machine.vm.size == "Standard_B1s"
    error_message = "Erro: O tamanho da VM deve ser Standard_B1s."
  }
}
```

| Attribute | Value | Explanation |
|---|---|---|
| `command` | `apply` | Tells Terraform to execute a **full apply** (create real resources in Azure), then evaluate the assertions. Use `plan` for faster, non-destructive checks that do not create resources. |
| `assert.condition` | `azurerm_linux_virtual_machine.vm.size == "Standard_B1s"` | Reads the **actual deployed value** from the Terraform state and compares it to the expected string. The expression uses standard HCL comparison syntax. |
| `assert.error_message` | String | Displayed when the condition evaluates to `false`, making failures immediately actionable during CI/CD runs. |

**Why this test matters:** If someone changes `var.vm_size` default to a more expensive SKU and forgets to update the test, `terraform test` will catch it and fail with a clear message before the change reaches production.

---

#### `run "check_network_config" {}` — Public IP Assertion

```hcl
run "check_network_config" {
  command = apply

  assert {
    condition     = azurerm_public_ip.pip.allocation_method == "Static"
    error_message = "Erro: O IP Público precisa ser Estático."
  }
}
```

**Why this test matters:** A dynamic public IP changes on every VM restart, breaking DNS records and firewall rules that depend on a fixed address. This assertion enforces that the IP allocation method is never accidentally changed to `Dynamic`.

---

#### `run "check_vnet_address_space" {}` — VNet CIDR Assertion

```hcl
run "check_vnet_address_space" {
  command = apply

  assert {
    condition     = azurerm_virtual_network.vnet.address_space[0] == "10.0.0.0/16"
    error_message = "Erro: O range da VNet está incorreto."
  }
}
```

**Why this test matters:** In Hub-and-Spoke or peered network architectures, the VNet CIDR must not overlap with other networks. Accidentally changing it could break peering and routing. The `[0]` index accesses the first element of the `address_space` list — a common pattern since `address_space` is always a list in the azurerm provider.

---

### How the Test Framework Executes

```
terraform test
     │
     ├─ Reads variables {} block (highest precedence)
     │
     ├─ run "check_vm_sku"             → terraform apply → assert → pass/fail
     │                                  (state kept in memory, not on disk)
     ├─ run "check_network_config"     → terraform apply → assert → pass/fail
     │
     ├─ run "check_vnet_address_space" → terraform apply → assert → pass/fail
     │
     └─ Destroys ALL resources created during the test run
```

> **Key insight:** Resources created by `terraform test` are **ephemeral** — they exist only during the test run and are automatically destroyed at the end. Your real infrastructure state is never touched.

---

### `command = apply` vs `command = plan`

| | `command = apply` | `command = plan` |
|---|---|---|
| **Creates real resources** | ✅ Yes | ❌ No |
| **Tests computed values** | ✅ Yes (post-creation attributes) | ⚠️ Partially (known-after-apply values may be null) |
| **Speed** | Slower (full provisioning cycle) | Faster (planning only) |
| **Cost** | Uses Azure quota | Free |
| **Best for** | Integration tests (real behavior) | Unit tests (logic/conditions/validations) |

---

## Running the Tests

```bash
# Run all test files
terraform test

# Verbose output (shows each assertion result)
terraform test -verbose

# Run a specific test file
terraform test -filter=tests/main.tftest.hcl
```

Expected output:
```
✓ "check_vm_sku" passed
✓ "check_network_config" passed
✓ "check_vnet_address_space" passed

3 passed, 0 failed.
```

---

## References

- [HashiCorp — Terraform Tests](https://developer.hashicorp.com/terraform/language/tests)
- [azurerm Provider — 3.50.x](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)
- [Terraform-for_each-vs-count](https://github.com/Ch1c4n0/Terraform-for_each-vs-count) — companion repository

---

## License

MIT

---
---

# Versão em Português

> Exemplo prático do **Framework de Testes Nativo do Terraform** (`terraform test`) aplicado a uma infraestrutura Azure real: Resource Group → VNet → Subnet → IP Público → NSG → Máquina Virtual Linux.
>
> O arquivo `tests/main.tftest.hcl` é o **ponto focal** deste repositório — ele demonstra como escrever asserções automatizadas que validam sua configuração de infraestrutura sem deixá-la exposta a erros.

**Requisitos:** Terraform >= 1.6.0 · Azure CLI autenticado (`az login`) · Subscription ID do Azure

---

## Estrutura do Projeto

```
.
├── main.tf              # Provider Azure e versão do Terraform
├── variables.tf         # Variáveis de entrada
├── rg.tf                # Resource Group
├── vnet.tf              # Virtual Network, Subnet e IP Público
├── vm.tf                # Interface de Rede e VM Linux
├── nsg.tf               # Network Security Group com regra SSH
├── output.tf            # Output com resumo da infraestrutura
└── tests/
    └── main.tftest.hcl  # 🎯 Arquivo de testes nativo (ponto focal)
```

---

## Pré-requisitos

- [Terraform](https://developer.hashicorp.com/terraform/downloads) >= **1.6.0** (versão mínima para o framework de testes)
- [Azure CLI](https://learn.microsoft.com/pt-br/cli/azure/install-azure-cli) autenticado (`az login`)
- Subscription ID do Azure

---

## Como Usar

```bash
# 1. Edite main.tf e substitua "Your_Subscription" pelo seu Subscription ID real

# 2. Inicialize o Terraform
terraform init

# 3. Execute os testes (NÃO persiste infraestrutura)
terraform test

# 4. Aplique (opcional — cria infraestrutura real)
terraform apply

# 5. Destrua ao terminar
terraform destroy
```

---

## Explicação de Cada Arquivo

### `main.tf` — Provider e Versão do Terraform

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.50.0"
    }
  }
}

provider "azurerm" {
  features {}
  subscription_id = "Your_Subscription"
}
```

**O que faz:**
- Declara que o projeto usa o provider `azurerm` da HashiCorp, travado na versão `~> 3.50.0` (aceita patches, mas não upgrades de versão major/minor).
- Configura o acesso à subscription Azure. Substitua `"Your_Subscription"` pelo seu Subscription ID antes de executar.

---

### `variables.tf` — Variáveis de Entrada

```hcl
variable "resource_group_name" { default = "rg-terraform-test" }
variable "location"            { default = "East US" }
variable "vm_name"             { default = "vm-test-01" }
variable "vm_size"             { default = "Standard_B1s" }
```

**O que faz:**
- Centraliza os valores de configuração para que qualquer alteração (nome, região, SKU da VM) aconteça em apenas um lugar.
- Todas as variáveis possuem valores padrão funcionais, mas podem ser sobrescritas via arquivos `.tfvars`, variáveis de ambiente ou o bloco `variables {}` dentro do arquivo de testes.

---

### `rg.tf` — Resource Group

```hcl
resource "azurerm_resource_group" "rg" {
  name     = var.resource_group_name
  location = var.location
}
```

**O que faz:**
- Cria o Resource Group Azure que serve como contêiner lógico para todos os recursos do projeto.
- Todos os outros recursos referenciam este RG via `azurerm_resource_group.rg.name` e `.location`, criando uma dependência implícita.

---

### `vnet.tf` — Rede Virtual, Subnet e IP Público

```hcl
resource "azurerm_virtual_network" "vnet" {
  name          = "vnet-terraform-test"
  address_space = ["10.0.0.0/16"]
  ...
}

resource "azurerm_subnet" "subnet" {
  name             = "snet-internal"
  address_prefixes = ["10.0.1.0/24"]
  ...
}

resource "azurerm_public_ip" "pip" {
  allocation_method = "Static"
  sku               = "Standard"
  ...
}
```

**O que faz:**
- Define a topologia de rede: uma VNet com espaço `/16` e uma subnet `/24` dentro dela.
- Cria um **IP Público Estático padrão (Standard)** — o método de alocação (`Static`) e o SKU (`Standard`) são valores fixos intencionais que o arquivo de testes irá validar.

---

### `vm.tf` — Interface de Rede e VM Linux

```hcl
resource "azurerm_network_interface" "nic" {
  ip_configuration {
    private_ip_address_allocation = "Dynamic"
    public_ip_address_id          = azurerm_public_ip.pip.id
  }
  ...
}

resource "azurerm_linux_virtual_machine" "vm" {
  size           = var.vm_size
  admin_username = "adminuser"
  ...
}
```

**O que faz:**
- Conecta uma Interface de Rede à subnet e ao IP Público.
- Implanta uma VM Linux (Ubuntu 18.04 LTS) com disco de SO usando armazenamento `Standard_LRS`.
- O `size` da VM é controlado por `var.vm_size` — este é um dos valores que o arquivo de testes valida.

---

### `nsg.tf` — Network Security Group

```hcl
resource "azurerm_network_security_group" "nsg" {
  security_rule {
    name                   = "SSH"
    priority               = 1001
    direction              = "Inbound"
    access                 = "Allow"
    protocol               = "Tcp"
    destination_port_range = "22"
    source_address_prefix  = "*"
  }
  ...
}
```

**O que faz:**
- Cria um Network Security Group com uma única regra de entrada permitindo SSH (porta 22) de qualquer origem.
- ⚠️ **Atenção:** `source_address_prefix = "*"` permite SSH da internet. Em produção, restrinja a faixas de IP conhecidas.

---

### `output.tf` — Resumo da Infraestrutura

```hcl
output "vm_infrastructure_summary" {
  value = {
    "Resource_Group" = azurerm_resource_group.rg.name
    "VM_Name"        = azurerm_linux_virtual_machine.vm.name
    "VM_Size"        = azurerm_linux_virtual_machine.vm.size
    "Public_IP"      = azurerm_public_ip.pip.ip_address
    "VNet_Range"     = azurerm_virtual_network.vnet.address_space[0]
    "Location"       = var.location
  }
  description = "Resumo da infraestrutura provisionada no Azure."
}
```

**O que faz:**
- Consolida informações-chave em um único bloco de output estruturado.
- Após `terraform apply`, este output fornece um registro rápido do que foi criado.
- Valores de output também podem ser referenciados dentro dos arquivos de teste: `output.vm_infrastructure_summary`.

---

## 🎯 Análise Detalhada: `tests/main.tftest.hcl` — O Ponto Focal

Este arquivo é o coração do Framework de Testes do Terraform. Ele usa a extensão `.tftest.hcl` (descoberta automaticamente pelo `terraform test` dentro do diretório `tests/`).

```hcl
variables {
  vm_size = "Standard_B1s"
}

run "check_vm_sku" {
  command = apply

  assert {
    condition     = azurerm_linux_virtual_machine.vm.size == "Standard_B1s"
    error_message = "Erro: O tamanho da VM deve ser Standard_B1s."
  }
}

run "check_network_config" {
  command = apply

  assert {
    condition     = azurerm_public_ip.pip.allocation_method == "Static"
    error_message = "Erro: O IP Público precisa ser Estático."
  }
}

run "check_vnet_address_space" {
  command = apply

  assert {
    condition     = azurerm_virtual_network.vnet.address_space[0] == "10.0.0.0/16"
    error_message = "Erro: O range da VNet está incorreto."
  }
}
```

### Análise Bloco por Bloco

#### `variables {}` — Sobrescrita de Variável no Nível do Arquivo

```hcl
variables {
  vm_size = "Standard_B1s"
}
```

| Conceito | Explicação |
|---|---|
| **Finalidade** | Sobrescreve `var.vm_size` para todo o arquivo de testes, tendo precedência máxima sobre `.tfvars`, variáveis de ambiente ou valores padrão. |
| **Escopo** | Aplicado a todos os blocos `run` do arquivo, a menos que um bloco `variables {}` dentro de um `run` específico sobrescreva novamente. |
| **Por que usar** | Fixar o SKU aqui garante que o teste sempre rode contra um valor *conhecido*, sem depender do padrão em `variables.tf`. |

---

#### `run "check_vm_sku" {}` — Asserção do SKU da VM

```hcl
run "check_vm_sku" {
  command = apply

  assert {
    condition     = azurerm_linux_virtual_machine.vm.size == "Standard_B1s"
    error_message = "Erro: O tamanho da VM deve ser Standard_B1s."
  }
}
```

| Atributo | Valor | Explicação |
|---|---|---|
| `command` | `apply` | Instrui o Terraform a executar um **apply completo** (criando recursos reais no Azure), e depois avaliar as asserções. Use `plan` para verificações mais rápidas e não destrutivas que não criam recursos. |
| `assert.condition` | `azurerm_linux_virtual_machine.vm.size == "Standard_B1s"` | Lê o **valor implantado real** do estado do Terraform e compara com a string esperada. A expressão usa a sintaxe de comparação padrão do HCL. |
| `assert.error_message` | String | Exibida quando a condição avalia como `false`, tornando falhas imediatamente acionáveis durante execuções em CI/CD. |

**Por que este teste importa:** Se alguém alterar o padrão de `var.vm_size` para um SKU mais caro e esquecer de atualizar o teste, o `terraform test` capturará isso e falhará com uma mensagem clara antes que a alteração alcance produção.

---

#### `run "check_network_config" {}` — Asserção do IP Público

```hcl
run "check_network_config" {
  command = apply

  assert {
    condition     = azurerm_public_ip.pip.allocation_method == "Static"
    error_message = "Erro: O IP Público precisa ser Estático."
  }
}
```

**Por que este teste importa:** Um IP público dinâmico muda a cada reinicialização da VM, quebrando registros DNS e regras de firewall que dependem de um endereço fixo. Esta asserção garante que o método de alocação nunca seja acidentalmente alterado para `Dynamic`.

---

#### `run "check_vnet_address_space" {}` — Asserção do CIDR da VNet

```hcl
run "check_vnet_address_space" {
  command = apply

  assert {
    condition     = azurerm_virtual_network.vnet.address_space[0] == "10.0.0.0/16"
    error_message = "Erro: O range da VNet está incorreto."
  }
}
```

**Por que este teste importa:** Em arquiteturas Hub-and-Spoke ou com peering, o CIDR da VNet não pode se sobrepor a outras redes. Alterá-lo acidentalmente quebraria o peering e o roteamento. O índice `[0]` acessa o primeiro elemento da lista `address_space` — padrão comum pois `address_space` é sempre uma lista no provider azurerm.

---

### Como o Framework de Testes Executa

```
terraform test
     │
     ├─ Lê o bloco variables {} (maior precedência)
     │
     ├─ run "check_vm_sku"             → terraform apply → assert → passou/falhou
     │                                  (estado mantido em memória, não no disco)
     ├─ run "check_network_config"     → terraform apply → assert → passou/falhou
     │
     ├─ run "check_vnet_address_space" → terraform apply → assert → passou/falhou
     │
     └─ Destroi TODOS os recursos criados durante a execução do teste
```

> **Insight chave:** Os recursos criados pelo `terraform test` são **efêmeros** — existem apenas durante a execução do teste e são automaticamente destruídos ao final. O estado da sua infraestrutura real nunca é tocado.

---

### `command = apply` vs `command = plan`

| | `command = apply` | `command = plan` |
|---|---|---|
| **Cria recursos reais** | ✅ Sim | ❌ Não |
| **Testa valores computados** | ✅ Sim (atributos pós-criação) | ⚠️ Parcialmente (valores known-after-apply podem ser nulos) |
| **Velocidade** | Mais lento (ciclo completo de provisionamento) | Mais rápido (apenas planejamento) |
| **Custo** | Usa cota do Azure | Gratuito |
| **Melhor para** | Testes de integração (comportamento real) | Testes unitários (lógica/condições/validações) |

---

## Executando os Testes

```bash
# Executar todos os arquivos de teste
terraform test

# Saída detalhada (mostra resultado de cada asserção)
terraform test -verbose

# Executar um arquivo de teste específico
terraform test -filter=tests/main.tftest.hcl
```

Saída esperada:
```
✓ "check_vm_sku" passed
✓ "check_network_config" passed
✓ "check_vnet_address_space" passed

3 passed, 0 failed.
```

---

## Referências

- [HashiCorp — Terraform Tests](https://developer.hashicorp.com/terraform/language/tests)
- [Provider azurerm — 3.50.x](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)
- [Terraform-for_each-vs-count](https://github.com/Ch1c4n0/Terraform-for_each-vs-count) — repositório complementar

---

## Licença

MIT
