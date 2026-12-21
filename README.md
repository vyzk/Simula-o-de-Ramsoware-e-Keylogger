
## Ransomware Simulado — Conceitos Estudados

um ransomware é um tipo de malware que restringe o acesso da vítima aos seus próprios dados, normalmente por meio de criptografia, e exige um "resgate" que é geralmente financeiro para restaurar o acesso.

Conceitos abordados no estudo:

| Etapa conceitual | O que representa |
|---|---|
| Geração de arquivos de teste | Simular um conjunto de "documentos da vítima" em ambiente isolado |
| Criptografia simétrica (ex.: Fernet, da biblioteca `cryptography`) | Como uma chave única pode cifrar e decifrar arquivos rapidamente |
| Armazenamento/perda da chave | Por que a posse (ou não) da chave é o que dá poder ao atacante |
| Mensagem de "resgate" | Como o malware comunica a exigência à vítima (texto de intimidação, prazo, forma de pagamento) |
| Processo de decriptação | Como, teoricamente, o acesso é restaurado quando (e se) a chave é entregue |

Principais aprendizados:
- A criptografia em si é uma tecnologia neutra e extremamente útil (usada em bancos, mensageria, etc.); o que torna um ransomware malicioso é o uso não autorizado dela contra os dados de terceiros.
- Backups atualizados e desconectados da rede são a defesa mais eficaz, pois tornam o "sequestro" irrelevante.
- Grande parte dos ataques reais de ransomware começa por phishing ou exploração de vulnerabilidades conhecidas não corrigidas (patches ausentes).

---

## ⌨️ Keylogger Simulado — Conceitos Estudados

um keylogger é um software que registra as teclas digitadas pelo usuário, podendo capturar senhas, mensagens e dados sensíveis sem o conhecimento da vítima.

Conceitos abordados no estudo:

| Etapa conceitual | O que representa |
|---|---|
| Captura de eventos de teclado (ex.: biblioteca `pynput`) | Como um software pode "escutar" eventos do sistema operacional |
| Registro em arquivo de log (`.txt`) | Como os dados capturados são armazenados localmente |
| Discussão sobre furtividade | Por que malwares reais tentam se esconder de antivírus e do usuário (sem detalhar técnicas de evasão) |
| Discussão sobre exfiltração de dados | Por que atacantes buscam formas de enviar os dados capturados para fora da máquina da vítima (ex.: e-mail, servidores remotos), sem detalhar implementação |

**Principais aprendizados**:
- Keyloggers costumam ser instalados via **engenharia social** (anexos de e-mail, downloads falsos, pendrives infectados) ou por acesso físico não autorizado ao dispositivo.
- Soluções de segurança (antivírus/EDR) monitoram comportamentos suspeitos (ex.: processos que interceptam eventos de teclado) e não apenas assinaturas de arquivo.
- Autenticação multifator (MFA) reduz drasticamente o impacto de uma senha capturada, pois o atacante ainda precisaria do segundo fator.
- 
---

## Reflexão sobre Defesa e Prevenção

Medidas que mitigam tanto ransomware quanto keyloggers (e malwares em geral):

### Prevenção técnica
- **Antivírus/EDR atualizado**: detecção por assinatura e por comportamento (heurística).
- **Firewall** bem configurado: bloqueia comunicação não autorizada de saída (ex.: um malware tentando enviar dados para um servidor externo).
- **Atualizações e patches**: grande parte dos ataques explora vulnerabilidades já corrigidas pelos fabricantes.
- **Backups regulares e offline**: principal defesa contra ransomware.
- **Sandboxing**: executar arquivos suspeitos em ambiente isolado antes de rodar no sistema real.
- **Autenticação multifator (MFA)**: reduz o impacto de credenciais capturadas.
- **Princípio do menor privilégio**: usuários e processos devem ter apenas as permissões estritamente necessárias.

### Prevenção humana (conscientização)
- Treinamento contra **phishing** e engenharia social.
- Cuidado ao abrir anexos e executar arquivos de fontes desconhecidas.
- Verificação de remetentes e links antes de clicar.
- Cultura de **reportar** comportamentos suspeitos em vez de ocultar incidentes.

### Resposta a incidentes
- Ter um plano documentado de resposta (isolar a máquina, não pagar resgates, acionar equipe de segurança/CSIRT).
- Monitoramento contínuo de logs e tráfego de rede.
- Comunicação transparente em caso de vazamento de dados (inclusive por obrigações legais, como a LGPD no Brasil).
---
