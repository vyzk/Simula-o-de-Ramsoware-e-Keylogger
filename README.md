# 🛡️ Simulação Educacional de Malwares em Python — Ransomware e Keylogger

> Projeto desenvolvido como parte do desafio de projeto da trilha de Cibersegurança (DIO), com o objetivo de **compreender, documentar e refletir** sobre o funcionamento de malwares simples, em ambiente controlado e **exclusivamente para fins educacionais**.

⚠️ **Aviso legal e ético**: Este repositório tem caráter **estritamente didático**. Nenhum dos conceitos aqui descritos deve ser usado para acessar, monitorar, criptografar ou extrair dados de sistemas ou de terceiros sem autorização explícita. Utilizar técnicas como as descritas abaixo contra sistemas ou pessoas sem consentimento é **crime** (no Brasil, enquadrado por exemplo na Lei 12.737/2012 — "Lei Carolina Dieckmann" — e no Marco Civil da Internet, além de outras legislações conforme o país). Os testes relacionados a este projeto foram feitos apenas com arquivos e máquinas próprias, em ambiente isolado.

---

## 📌 Sobre o Desafio

Este projeto faz parte de um desafio prático cujo objetivo é colocar em prática o conteúdo estudado sobre:

- Funcionamento de **Ransomware** (sequestro de dados via criptografia);
- Funcionamento de **Keylogger** (captura de teclas digitadas);
- Estratégias de **defesa e prevenção** contra esse tipo de ameaça.

A proposta do curso permite duas abordagens: implementar os códigos de exemplo em ambiente controlado, **ou** documentar detalhadamente os estudos, reflexões e aprendizados sobre o tema. Este repositório segue o segundo caminho, com foco em documentação técnica e conceitual.

## 🎯 Objetivos de Aprendizagem

- [x] Compreender o funcionamento prático de Ransomware e Keylogger;
- [x] Identificar como esses malwares exploram vulnerabilidades técnicas e falhas humanas (engenharia social);
- [x] Refletir sobre estratégias de defesa e prevenção;
- [x] Documentar o processo de estudo e utilizar o GitHub como portfólio técnico.

---

## 🧩 Estrutura do Repositório

```
.
├── README.md
├── images/
│   └── (capturas de tela e diagramas, se houver)
└── docs/
    ├── ransomware.md       # Aprofundamento sobre o estudo do ransomware
    ├── keylogger.md        # Aprofundamento sobre o estudo do keylogger
    └── defesa.md           # Medidas de prevenção e defesa
```

> Este projeto **não contém scripts executáveis**. A documentação abaixo descreve os conceitos, as ferramentas estudadas e as reflexões obtidas durante o curso, sem detalhar implementações operacionais de ataque.

---

## 🔐 Ransomware Simulado — Conceitos Estudados

**O que é**: um ransomware é um tipo de malware que restringe o acesso da vítima aos seus próprios dados — normalmente por meio de criptografia — e exige um "resgate" (geralmente financeiro) para restaurar o acesso.

**Conceitos abordados no estudo**:

| Etapa conceitual | O que representa |
|---|---|
| Geração de arquivos de teste | Simular um conjunto de "documentos da vítima" em ambiente isolado |
| Criptografia simétrica (ex.: Fernet, da biblioteca `cryptography`) | Como uma chave única pode cifrar e decifrar arquivos rapidamente |
| Armazenamento/perda da chave | Por que a posse (ou não) da chave é o que dá poder ao atacante |
| Mensagem de "resgate" | Como o malware comunica a exigência à vítima (texto de intimidação, prazo, forma de pagamento) |
| Processo de decriptação | Como, teoricamente, o acesso é restaurado quando (e se) a chave é entregue |

**Principais aprendizados**:
- A criptografia em si é uma tecnologia neutra e extremamente útil (usada em bancos, mensageria, etc.); o que torna um ransomware malicioso é o **uso não autorizado** dela contra os dados de terceiros.
- Backups atualizados e desconectados da rede (*offline* ou *air-gapped*) são a defesa mais eficaz, pois tornam o "sequestro" irrelevante.
- Grande parte dos ataques reais de ransomware começa por **phishing** ou exploração de vulnerabilidades conhecidas não corrigidas (patches ausentes).

➡️ Documentação detalhada em [`docs/ransomware.md`](docs/ransomware.md).

---

## ⌨️ Keylogger Simulado — Conceitos Estudados

**O que é**: um keylogger é um software (ou hardware) que registra as teclas digitadas pelo usuário, podendo capturar senhas, mensagens e dados sensíveis sem o conhecimento da vítima.

**Conceitos abordados no estudo**:

| Etapa conceitual | O que representa |
|---|---|
| Captura de eventos de teclado (ex.: biblioteca `pynput`) | Como um software pode "escutar" eventos do sistema operacional |
| Registro em arquivo de log (`.txt`) | Como os dados capturados são armazenados localmente |
| Discussão sobre furtividade | Por que malwares reais tentam se esconder de antivírus e do usuário (sem detalhar técnicas de evasão) |
| Discussão sobre exfiltração de dados | Por que atacantes buscam formas de enviar os dados capturados para fora da máquina da vítima (ex.: e-mail, servidores remotos), sem detalhar implementação |

> Por responsabilidade, este documento **não descreve passo a passo** como tornar um keylogger indetectável nem como automatizar o envio de dados capturados — esses detalhes constituem, na prática, um guia funcional de ataque. O valor educacional está em entender **a existência e o risco** dessas técnicas, não em reproduzi-las.

**Principais aprendizados**:
- Keyloggers costumam ser instalados via **engenharia social** (anexos de e-mail, downloads falsos, pendrives infectados) ou por acesso físico não autorizado ao dispositivo.
- Soluções de segurança (antivírus/EDR) monitoram comportamentos suspeitos (ex.: processos que interceptam eventos de teclado) e não apenas assinaturas de arquivo.
- Autenticação multifator (MFA) reduz drasticamente o impacto de uma senha capturada, pois o atacante ainda precisaria do segundo fator.

➡️ Documentação detalhada em [`docs/keylogger.md`](docs/keylogger.md).

---

## 🛡️ Reflexão sobre Defesa e Prevenção

Medidas que mitigam tanto ransomware quanto keyloggers (e malwares em geral):

### 1. Prevenção técnica
- **Antivírus/EDR atualizado**: detecção por assinatura e por comportamento (heurística).
- **Firewall** bem configurado: bloqueia comunicação não autorizada de saída (ex.: um malware tentando enviar dados para um servidor externo).
- **Atualizações e patches**: grande parte dos ataques explora vulnerabilidades já corrigidas pelos fabricantes.
- **Backups regulares e offline**: principal defesa contra ransomware.
- **Sandboxing**: executar arquivos suspeitos em ambiente isolado antes de rodar no sistema real.
- **Autenticação multifator (MFA)**: reduz o impacto de credenciais capturadas.
- **Princípio do menor privilégio**: usuários e processos devem ter apenas as permissões estritamente necessárias.

### 2. Prevenção humana (conscientização)
- Treinamento contra **phishing** e engenharia social.
- Cuidado ao abrir anexos e executar arquivos de fontes desconhecidas.
- Verificação de remetentes e links antes de clicar.
- Cultura de **reportar** comportamentos suspeitos em vez de ocultar incidentes.

### 3. Resposta a incidentes
- Ter um plano documentado de resposta (isolar a máquina, não pagar resgates, acionar equipe de segurança/CSIRT).
- Monitoramento contínuo de logs e tráfego de rede.
- Comunicação transparente em caso de vazamento de dados (inclusive por obrigações legais, como a LGPD no Brasil).

➡️ Documentação detalhada em [`docs/defesa.md`](docs/defesa.md).

---

## 📚 Referências e Materiais de Estudo

- [Python – Documentação Oficial](https://docs.python.org/3/)
- [Cryptography (Fernet)](https://cryptography.io/)
- [pynput – Biblioteca de Captura de Teclado](https://pypi.org/project/pynput/)
- [smtplib – Envio de E-mails com Python](https://docs.python.org/3/library/smtplib.html)
- [GitHub Quick Start](https://github.com/digitalinnovationone/github-quickstart)
- [Documentação do GitHub](https://docs.github.com/)
- [GitHub Markdown](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

## ✍️ Autor(a)

- Nome:
- LinkedIn:
- Curso: Trilha de Cibersegurança — DIO

## 📄 Licença

Este projeto é disponibilizado apenas para fins educacionais. Uso indevido das informações aqui descritas é de responsabilidade exclusiva de quem o faz.
