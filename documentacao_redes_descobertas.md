
# Documentação de Redes Descobertas

**Autora:** Wilianne
**Data:** 24/07/2025  
**Versão:** 1.0

## Redes Identificadas

| Nome Estimado | Subnet Descoberta | Finalidade Suposta                  |
|---------------|--------------------|-------------------------------------|
| corp_net      | 10.10.10.0/24      | Estações de trabalho e acesso geral |
| guest_net     | 10.10.30.0/24      | Rede de visitantes e testes externos|
| infra_net     | 10.10.50.0/24      | Infraestrutura e serviços internos  |

---

## Dispositivos por Rede

### corp_net

| IP             | Função              | Evidência                           |
|----------------|---------------------|-------------------------------------|
| 10.10.10.101   | Estação de trabalho | Responde ping                       |
| 10.10.10.127   | Estação de trabalho | Responde ping                       |
| 10.10.10.222   | Estação de trabalho | Responde ping                       |

### guest_net

| IP             | Função         | Evidência                                     |
|----------------|----------------|-----------------------------------------------|
| 10.10.30.10    | FTP Server     | Porta 21 aberta, acesso anônimo possível      |
| 10.10.30.11    | MySQL Server   | Porta 3306 aberta, responde com info da instância |
| 10.10.30.15    | Servidor SMB   | Porta 445, compartilhamentos detectados       |
| 10.10.30.17    | Servidor LDAP  | Porta 389 ativa, rootDSE disponível           |
| 10.10.30.117   | Servidor Zabbix| HTTP na porta 80, painel acessível            |

### infra_net

| IP             | Função              | Evidência                      |
|----------------|---------------------|--------------------------------|
| 10.10.50.1     | Servidor de arquivos| Responde ping                  |
| 10.10.50.2     | Servidor genérico   | Responde ping                  |
| 10.10.50.3~6   | Infra não identificada | Responde ping               |

---

## Observações de Risco

- `guest_net` possui múltiplos serviços sensíveis expostos ao ambiente externo.
- A `infra_net` deveria estar completamente isolada da `guest_net`.
- Zabbix está acessível sem autenticação — risco de controle total da rede.
- FTP anônimo e MySQL abertos representam riscos graves de vazamento de dados.
- Não há firewall entre as redes — risco de movimentação lateral.

