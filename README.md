# IaC na Automação de Redes Corporativas (AWS)

## Sobre o Experimento

Este repositório reúne os scripts declarativos (Terraform) e os playbooks de configuração pós-provisionamento (Ansible) utilizados na avaliação experimental controlada que comparou dois métodos de implantação de uma rede corporativa de referência na **AWS** (`us-east-1`, 100% *AWS Free Tier*), com **N = 5 repetições independentes** por cenário:

- **Cenário A (Controle):** provisionamento manual via Console Web da AWS e configuração do Nginx via SSH.
- **Cenário B (Tratamento):** provisionamento automatizado via **Terraform**, configuração via **Ansible** (executado em ambiente WSL2/Ubuntu) e versionamento com **Git**.

### Registros Audiovisuais (Auditabilidade — ACM, 2020)

- **Cenário A — Configuração Manual (N = 5):** [Assistir no YouTube](https://www.youtube.com/watch?v=wFs-L3JdOkY)
- **Cenário B — Automação com Terraform + Ansible (N = 5):** [Assistir no YouTube](https://www.youtube.com/watch?v=1dyc1LTjhxs)

---

## Arquitetura de Referência (AWS Free Tier)

Todos os recursos abaixo foram provisionados de forma idêntica nos dois cenários:

| Recurso | Especificação |
| --- | --- |
| **VPC** | `tcc-vpc` (`10.0.0.0/16`, DNS hostnames habilitado) |
| **Sub-redes Públicas (2)** | `tcc-pub-1` (`10.0.1.0/24`, `us-east-1a`) e `tcc-pub-2` (`10.0.2.0/24`, `us-east-1b`) |
| **Sub-redes Privadas (2)** | `tcc-priv-1` (`10.0.3.0/24`, `us-east-1a`) e `tcc-priv-2` (`10.0.4.0/24`, `us-east-1b`) |
| **Internet Gateway** | `tcc-igw` anexado à VPC |
| **Tabela de Rotas Pública** | `tcc-pub-rt` com rota `0.0.0.0/0 -> tcc-igw` associada às sub-redes públicas |
| **Security Group** | `tcc-web-sg` (entrada SSH 22 e HTTP 80; saída liberada `protocol = "-1"`) |
| **Instância EC2** | `tcc-ec2-teste` (`t3.micro`, Amazon Linux 2023 + servidor web Nginx) |

> **Nota de segurança:** o acesso SSH (`0.0.0.0/0`) e a ausência de NAT Gateway nas sub-redes privadas são simplificações adotadas exclusivamente para este ambiente efêmero de laboratório dentro do AWS Free Tier. Em produção, recomenda-se restringir o bloco CIDR de origem ou utilizar o **AWS Systems Manager Session Manager**.

---

## Estrutura do Repositório

```text
.
├── main.tf          # Definição declarativa da rede e instância EC2 na AWS (Terraform)
├── inventory.ini    # Inventário de host e credenciais SSH para o Ansible
├── playbook.yml     # Playbook Ansible para instalação e ativação do Nginx
├── .gitignore       # Exclusão de chaves privadas (.pem) e arquivos de estado (.tfstate)
└── README.md        # Documentação do experimento
