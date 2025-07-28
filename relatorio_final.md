# Relatório Técnico

**Autora:** Wilianne
**Data:** 24/07/2025  
**Versão:** 1.0

---

## Sumário Executivo

Este relatório apresenta a análise de uma rede segmentada em ambiente Docker, com foco em identificar exposição de serviços e falhas de segmentação. As redes `corp_net`, `guest_net` e `infra_net` foram exploradas com ferramentas de varredura, resultando na descoberta de diversos serviços expostos, incluindo FTP anônimo, MySQL acessível externamente, LDAP e SMB não restritos e um painel Zabbix público. A análise concluiu que há risco real de movimentação lateral e necessidade urgente de segmentação efetiva.

---

## Objetivo

Analisar a rede simulada para identificar exposição, segmentação e riscos operacionais.

---

## Escopo

Ambiente docker simulado com múltiplos hosts e redes segmentadas.

---

## Metodologia

- Ferramentas: nmap, rustscan, netdiscover, ping, ftp-anon, mysql-info, ldap-rootdse
- Coleta ativa de dados de rede
- Análise manual e documentada via terminal no container analyst

---

## Diagrama de Rede

Ver anexo: `diagrama_redes.drawio`
`documentacao_redes_descobertas.md`

---

## Diagnóstico (Achados)

- 10.10.30.10 - FTP - Porta 21  
  Risco: login anônimo habilitado  
  Evidência: `nmap -p 21 --script ftp-anon`

- 10.10.30.11 - MySQL - Porta 3306  
  Risco: acesso externo sem autenticação  
  Evidência: `nmap -p 3306 --script mysql-info`

- 10.10.30.15 - SMB - Porta 445  
  Risco: compartilhamento de arquivos acessível  
  Evidência: `nmap -p 445 --script smb-enum-shares`

- 10.10.30.17 - LDAP - Porta 389  
  Risco: exposição do rootDSE  
  Evidência: `nmap -p 389 --script ldap-rootdse`

- 10.10.30.117 - HTTP (Zabbix) - Porta 80  
  Risco: painel web acessível sem autenticação  
  Evidência: `curl http://10.10.30.117`

---

## Recomendações

- Desativar login anônimo no serviço FTP
- Restringir o acesso ao MySQL por firewall interno
- Remover ou isolar compartilhamentos SMB não essenciais
- Restringir consultas públicas ao LDAP
- Proteger o painel do Zabbix com autenticação robusta

---

## Plano de Ação (80/20)

| Ação                                 | Impacto | Facilidade | Prioridade |
| ------------------------------------ | ------- | ---------- | ---------- |
| Bloquear FTP anônimo                 | Alto    | Alta       | Alta       |
| Restringir acesso ao MySQL           | Alto    | Média      | Alta       |
| Aplicar segmentação real entre redes | Alto    | Média      | Alta       |
| Proteger o painel Zabbix             | Médio   | Alta       | Média      |
| Restringir LDAP e SMB                | Médio   | Média      | Média      |

---

## Conclusão

A rede simulada apresenta exposição significativa de serviços sensíveis e ausência de segmentação efetiva. A comunicação entre redes está liberada, permitindo potencial movimentação lateral. Recomenda-se aplicar as ações de mitigação listadas com base no princípio de Pareto (80/20), priorizando bloqueios simples que reduzem grandes riscos.

---

## Anexos

- `inventario.xlsx`
- `diagrama_rede.drawio`
- `documentacao_redes_descobertas.md`
- `prints.pdf`
- Saídas de comandos (nmap, rustscan, curl, etc.)
