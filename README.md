# Análise de Rede Segmentada — Descoberta de Serviços Expostos

Análise de segurança de uma rede corporativa simulada em **Docker**, com três sub-redes (`corp_net`, `guest_net`, `infra_net`), para identificar serviços expostos e falhas de segmentação.

## Resultado
- **3 sub-redes** mapeadas e documentadas (`10.10.10.0/24`, `10.10.30.0/24`, `10.10.50.0/24`)
- **5 serviços expostos** encontrados:

| Host | Serviço | Risco |
|---|---|---|
| 10.10.30.10 | FTP (21) | login anônimo habilitado |
| 10.10.30.11 | MySQL (3306) | acesso externo sem autenticação |
| 10.10.30.15 | SMB (445) | compartilhamentos acessíveis |
| 10.10.30.17 | LDAP (389) | rootDSE exposto |
| 10.10.30.117 | HTTP / Zabbix (80) | painel acessível sem autenticação |

- Conclusão: comunicação liberada entre as redes → risco real de **movimentação lateral**.
- Plano de ação priorizado pelo princípio **80/20** (bloquear FTP anônimo, restringir MySQL, segmentar as redes…).

## Ferramentas
`nmap` (scripts NSE: ftp-anon, mysql-info, smb-enum-shares, ldap-rootdse) · `rustscan` · `netdiscover` · `ping` · `curl` · Docker

## Arquivos
| Arquivo | Conteúdo |
|---|---|
| [`relatorio_final.md`](relatorio_final.md) | Relatório técnico: sumário executivo, metodologia, achados, recomendações e plano de ação |
| [`documentacao_redes_descobertas.md`](documentacao_redes_descobertas.md) | Redes, hosts e serviços identificados |
| `diagrama_redes.drawio.pdf` | Diagrama da rede |
| `inventario.xlsx` | Inventário de ativos |
| `prints.pdf` | Evidências (saídas dos comandos) |

## O que aprendi
Enumeração de rede com Nmap/NSE, identificação de serviços mal configurados, documentação de evidências e como priorizar correções por impacto × facilidade.

> Projeto educacional em ambiente controlado.
