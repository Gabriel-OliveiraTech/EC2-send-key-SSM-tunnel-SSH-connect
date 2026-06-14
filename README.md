# EC2 send-key + SSM tunnel + SSH connect

Acesso SSH a uma instância EC2 **privada** (sem IP público, sem porta 22 aberta para a internet) através de um **bastion host**, usando **AWS Systems Manager (SSM)** + **EC2 Instance Connect** — sem precisar de chaves SSH persistentes na instância e sem expor a rede.

O script `EC2-send-key+SSM-tunel+SSH-connect.sh` automatiza todo o fluxo em 3 etapas:

1. **Envia** uma chave pública SSH temporária para a instância de destino (válida por **60 segundos**) via EC2 Instance Connect.
2. **Abre** um túnel SSM (`AWS-StartPortForwardingSessionToRemoteHost`) através do bastion: `localhost:<porta_local>` → bastion → `target:22`.
3. **Conecta** via SSH pelo túnel, antes que a chave temporária expire.

Ao encerrar a sessão SSH, o túnel SSM é fechado automaticamente.

---

## Por que essa abordagem?

| Vantagem | Descrição |
|----------|-----------|
| 🔒 **Sem portas abertas** | A instância de destino não precisa de porta 22 exposta à internet — todo o tráfego passa pelo SSM. |
| 🔑 **Sem chaves persistentes** | A chave pública é injetada temporariamente (60s) via EC2 Instance Connect. Nada fica armazenado na instância. |
| 🌐 **Sem IP público** | Funciona com instâncias 100% privadas, em subnets sem rota direta para a internet. |
| 📜 **Auditável** | As sessões SSM ficam registradas no CloudTrail / Session Manager. |

---

## Arquitetura

![Fluxo da arquitetura: cliente → bastion (SSM) → target privado](images/aws_bastion_ssm_flow_light.gif)

O cliente envia a chave temporária ao **target** (EC2 Instance Connect), abre um túnel **SSM** através do **bastion** (`10.0.0.44`) e faz SSH em `localhost:<porta>`, que é encaminhado até o **target privado** (`WorkSpace-private`, `10.0.0.58:22`). O SSM Agent alcança o serviço pelos **VPC Endpoints** (`ssm` / `ssmmessages` / `ec2messages`).

---

## Pré-requisitos

### Na sua máquina (cliente)

- [AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) configurada (`aws configure --profile <nome>`).
- [Session Manager Plugin](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html) instalado (necessário para o `aws ssm start-session`).
- `nc` (netcat) e `ssh` disponíveis no PATH.
- Um par de chaves SSH (`~/.ssh/id_rsa` / `~/.ssh/id_rsa.pub`, ou outro de sua escolha).

### Na infraestrutura AWS

- **Bastion** com o **SSM Agent** ativo e uma **IAM Instance Profile** com a policy `AmazonSSMManagedInstanceCore`.
- **VPC Endpoints** de interface para o SSM (necessários quando as instâncias não têm saída para a internet):
  - `com.amazonaws.<região>.ssm`
  - `com.amazonaws.<região>.ssmmessages`
  - `com.amazonaws.<região>.ec2messages`
- **EC2 Instance Connect** habilitado na instância de destino (pacote `ec2-instance-connect`, presente por padrão no Amazon Linux 2/2023).
- **Security Groups** permitindo a porta 22 do bastion para o target (tráfego interno da VPC).
- Permissões IAM no perfil usado para:
  - `ec2-instance-connect:SendSSHPublicKey`
  - `ssm:StartSession` (com o documento `AWS-StartPortForwardingSessionToRemoteHost`)

---

## Configuração da infraestrutura (passo a passo)

### 1. VPC Endpoints para o SSM

Crie endpoints de interface do tipo **AWS services** para que as instâncias privadas alcancem o serviço SSM sem internet.

![Criação de VPC Endpoint - AWS services](images/Screenshot%20from%202026-06-13%2023-57-33.png)

Ao final, os três endpoints devem aparecer como **Available**:

![VPC Endpoints disponíveis: ssm, ssmmessages, ec2messages](images/Screenshot%20from%202026-06-14%2000-00-08.png)

> 💡 Como alternativa aos VPC Endpoints, o bastion pode ter saída para a internet via **NAT Gateway** (veja abaixo). Os endpoints são a opção mais segura/privada.

### 2. Roteamento da subnet privada

A subnet privada do target roteia o tráfego de saída (`0.0.0.0/0`) através de um **NAT Gateway**, e o tráfego interno (`10.0.0.0/26`) permanece `local` na VPC.

![Route table da subnet privada com NAT Gateway](images/Screenshot%20from%202026-06-14%2001-06-31.png)

### 3. Instâncias EC2

Neste exemplo temos duas instâncias na mesma VPC privada:

- **Bastion-Host** — `10.0.0.44` — alvo do SSM (entrada do túnel).
- **WorkSpace-private** — `10.0.0.58` — destino final do SSH.

![Instâncias EC2: Bastion-Host e WorkSpace-private](images/Screenshot%20from%202026-06-14%2003-59-54.png)

### 4. Security Groups

O encadeamento dos Security Groups garante que o tráfego só flua pelos caminhos esperados — sempre referenciando **outro SG** como origem/destino, nunca CIDRs abertos.

**Bastion (`Connectivity-bastion`) — regras de saída:** libera `443` (HTTPS) para o SG do VPC Endpoint do SSM e `22` (SSH) para o SG do target.

![Outbound rules do SG do bastion](images/Screenshot%20from%202026-06-14%2018-47-52.png)

**VPC Endpoint do SSM (`vpc-endpoint-ssm`) — regras de entrada:** aceita `443` (HTTPS) vindo do SG do bastion.

![Inbound rules do SG do VPC Endpoint](images/Screenshot%20from%202026-06-14%2018-47-27.png)

**Target (`WorkSpace-private`) — regras de entrada:** aceita `22` (SSH) **apenas** vindo do SG do bastion.

![Inbound rules do SG do target](images/Screenshot%20from%202026-06-14%2018-47-03.png)

| Security Group | Direção | Porta/Protocolo | Origem / Destino |
|----------------|---------|-----------------|------------------|
| `Connectivity-bastion` | Saída | 443 / HTTPS | SG `vpc-endpoint-ssm` |
| `Connectivity-bastion` | Saída | 22 / SSH | SG `WorkSpace-private` |
| `vpc-endpoint-ssm` | Entrada | 443 / HTTPS | SG `Connectivity-bastion` |
| `WorkSpace-private` | Entrada | 22 / SSH | SG `Connectivity-bastion` |

---

## Uso

Dê permissão de execução e rode o script:

```bash
chmod +x EC2-send-key+SSM-tunel+SSH-connect.sh
./EC2-send-key+SSM-tunel+SSH-connect.sh
```

O script é **interativo** e pergunta cada parâmetro (com valores padrão entre colchetes):

| Pergunta | Exemplo | Padrão |
|----------|---------|--------|
| AWS CLI profile name | `Connectivity-bastion` | — |
| Bastion EC2 instance ID (SSM target) | `i-0f10adbae8f8590bf` | — |
| Target EC2 instance ID (destino) | `i-04905540f8fca6ea8` | — |
| Target endpoint/IP (via bastion) | `10.0.0.58` | — |
| OS username | `ec2-user` | `ec2-user` |
| Caminho da chave pública SSH | `~/.ssh/teste.pub` | `~/.ssh/id_rsa.pub` |
| Porta local do túnel | `3000` | `2222` |

### Exemplo de execução

![Execução completa do script conectando ao Amazon Linux 2023](images/Screenshot%20from%202026-06-14%2017-05-05.png)

```
[1/3] Sending SSH public key to target i-04905540f8fca6ea8 via EC2 Instance Connect (valid for 60s)...
{
    "RequestId": "62819ed0-79b5-4e9d-ae5e-b5b80a16ae8e",
    "Success": true
}

[2/3] Starting SSM tunnel via bastion i-0f10adbae8f8590bf (localhost:3000 -> 10.0.0.58:22)...
Waiting for tunnel... ready.

[3/3] Connecting via SSH through localhost:3000...
       __|  __|_  )   Amazon Linux 2023
       _|  (     /
      ___|\___|___|
Last login: Sun Jun 14 19:12:11 2026 from 10.0.0.44
[ec2-user@ip-10-0-0-58 ~]$
```

> O `Last login ... from 10.0.0.44` confirma que a conexão chegou ao destino **através do bastion**.

---

## Como funciona (detalhes do script)

1. **Resolução de parâmetros** — expande `~` para `$HOME` e deriva o caminho da chave privada a partir da pública (`.pub` removido). Valida que ambas existem antes de prosseguir.

2. **Etapa 1 — envio da chave** (`aws ec2-instance-connect send-ssh-public-key`): injeta a chave pública no usuário do SO da instância de destino. Ela é aceita pelo `sshd` por apenas **60 segundos**.

3. **Etapa 2 — túnel SSM** (`aws ssm start-session` com `AWS-StartPortForwardingSessionToRemoteHost`): roda em background e encaminha `localhost:<porta_local>` até `target:22` passando pelo bastion. O script aguarda (até 30s, via `nc -z`) o túnel ficar pronto antes de seguir.

4. **Etapa 3 — SSH** (`ssh -p <porta_local> localhost`): conecta usando a chave privada. As flags `StrictHostKeyChecking=no` e `UserKnownHostsFile=/dev/null` evitam avisos de host desconhecido (a porta local muda a cada uso).

5. **Limpeza** — ao sair do SSH, o processo do túnel SSM (`SSM_PID`) é encerrado e o script retorna o mesmo código de saída do SSH.

---

## Solução de problemas

| Sintoma | Possível causa / solução |
|---------|--------------------------|
| `Error: public/private key not found` | Verifique o caminho informado; a chave privada precisa estar ao lado da pública (mesmo nome sem `.pub`). |
| `failed to send SSH public key` | Perfil sem permissão `ec2-instance-connect:SendSSHPublicKey`, instance ID ou usuário do SO incorretos, ou pacote `ec2-instance-connect` ausente no target. |
| `tunnel did not open after 30s` | Session Manager Plugin não instalado, bastion sem SSM Agent/IAM, VPC Endpoints ausentes, ou Security Group bloqueando. |
| `Permission denied (publickey)` ao conectar | Demorou mais de 60s entre etapas (chave expirou) — rode novamente; ou usuário do SO incorreto. |
| Conexão SSH ok mas não chega ao destino | Security Group do target não permite a porta 22 vinda do bastion, ou o endpoint/IP informado está errado. |

---

## Segurança

- A chave pública injetada é **efêmera (60s)** — não persiste na instância.
- Nenhuma porta da instância de destino é exposta à internet; todo o tráfego trafega pelo canal SSM autenticado por IAM.
- As sessões ficam **auditáveis** no AWS CloudTrail e no histórico do Session Manager.
- `StrictHostKeyChecking=no` é usado intencionalmente porque a porta local é descartável; em ambientes mais rígidos, considere fixar known_hosts.

---