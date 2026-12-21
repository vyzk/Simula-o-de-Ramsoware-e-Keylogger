# Defesa, Mitigação e Boas Práticas

## 1. Camada Técnica

| Medida | Como ajuda |
|---|---|
| **Antivírus / EDR atualizado** | Detecta ameaças conhecidas (assinatura) e comportamentos suspeitos (heurística/comportamental) |
| **Firewall** | Bloqueia comunicações não autorizadas de entrada e saída (ex.: tentativa de exfiltração de dados) |
| **Atualizações e patches** | Corrige vulnerabilidades conhecidas antes que sejam exploradas |
| **Backup regular e offline/imutável** | Neutraliza o impacto de um ransomware, pois os dados podem ser restaurados sem pagar resgate |
| **Sandboxing** | Executa arquivos suspeitos em ambiente isolado antes de liberar no sistema real |
| **Autenticação multifator (MFA)** | Reduz o impacto de uma senha vazada ou capturada |
| **Princípio do menor privilégio** | Limita o dano que um processo comprometido pode causar |
| **Segmentação de rede** | Impede que um malware se espalhe facilmente entre máquinas de uma rede corporativa |

## 2. Camada Humana

- **Conscientização e treinamento** contra phishing e engenharia social.
- Verificação de remetentes, domínios e links antes de clicar.
- Política de **não abrir anexos** de fontes desconhecidas ou não solicitadas.
- Cultura organizacional que **incentive reportar** incidentes rapidamente, sem medo de punição.

## 3. Resposta a Incidentes

1. **Isolar** a máquina/rede afetada imediatamente.
2. **Não pagar** resgates como prática padrão — não há garantia de recuperação e isso financia novos ataques.
3. Acionar a equipe de segurança (ou CSIRT) e, se aplicável, autoridades competentes.
4. Preservar evidências (logs, imagens de disco) para investigação forense.
5. Restaurar a partir de **backups íntegros e testados**.
6. Comunicar partes afetadas conforme exigências legais (ex.: LGPD, no Brasil).
7. Realizar um **post-mortem**: identificar a causa raiz e corrigir a vulnerabilidade explorada.

## Conclusão

A principal lição deste projeto é que a maioria dos ataques de ransomware e keylogger não depende de técnicas extremamente sofisticadas, mas sim da combinação entre falhas humanas e falhas técnicas básicas não corrigidas.
