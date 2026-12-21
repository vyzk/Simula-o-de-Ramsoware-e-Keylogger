# ⌨️ Estudo Aprofundado: Keylogger

## O que é

Um keylogger é um software (ou dispositivo de hardware) capaz de **registrar as teclas digitadas** por um usuário em um sistema. Pode capturar senhas, mensagens pessoais, dados bancários e qualquer outra informação digitada, sem que a vítima perceba.

## Tipos de keylogger

- **Baseado em software**: intercepta eventos do sistema operacional ou do driver de teclado.
- **Baseado em hardware**: um dispositivo físico conectado entre o teclado e o computador.
- **Baseado em navegador**: scripts maliciosos (ex.: via extensões ou JavaScript injetado) que capturam o que é digitado em formulários web.

## Conceitos técnicos estudados

- **Interceptação de eventos de teclado**: sistemas operacionais expõem APIs para monitorar eventos de entrada (usadas legitimamente, por exemplo, por softwares de acessibilidade ou atalhos de teclado globais). Bibliotecas como `pynput` encapsulam esse tipo de funcionalidade para fins de automação e testes — o mesmo mecanismo pode ser mal utilizado para fins maliciosos.
- **Registro em log**: os dados capturados costumam ser gravados localmente antes de qualquer envio.
- **Exfiltração de dados**: de forma conceitual, atacantes buscam mecanismos para transportar os dados capturados para fora da máquina da vítima (por exemplo, usando protocolos de e-mail como SMTP, ou outros canais de rede). **Este documento não detalha a implementação desse mecanismo**, pois isso equivaleria a fornecer um guia funcional de exfiltração de dados.
- **Furtividade (stealth)**: malwares reais tentam se esconder de antivírus, do gerenciador de tarefas e do próprio usuário. Por motivos éticos, as técnicas específicas de evasão **não são detalhadas** aqui — o importante, do ponto de vista defensivo, é saber que elas existem e por isso soluções de segurança modernas usam detecção **comportamental**, não apenas por assinatura de arquivo.

## Como esse tipo de ataque normalmente se instala

- Anexos de e-mail maliciosos (macros em documentos do Office, executáveis disfarçados).
- Downloads de softwares piratas ou de fontes não oficiais.
- Pendrives ou dispositivos USB infectados.
- Acesso físico não autorizado ao dispositivo.

## Reflexões e aprendizados

- A mesma API de captura de teclado usada por softwares legítimos (acessibilidade, atalhos globais, testes automatizados de interface) é a que sustenta um keylogger malicioso — reforçando que o risco está no **uso não autorizado e oculto**, não na tecnologia em si.
- Senhas isoladas não são suficientes: **autenticação multifator (MFA)** reduz drasticamente o impacto de uma credencial capturada, pois o atacante ainda precisaria do segundo fator (app autenticador, token físico, biometria).
- Gerenciadores de senha com preenchimento automático reduzem a exposição a keyloggers simples, pois o usuário digita menos senhas manualmente.
- Soluções de segurança modernas (EDR) monitoram **comportamento de processos** (ex.: um processo comum tentando interceptar eventos globais de teclado) e não apenas assinaturas conhecidas de arquivos maliciosos.

## Referências
- [pynput – Documentação oficial](https://pypi.org/project/pynput/)
- [smtplib – Documentação oficial](https://docs.python.org/3/library/smtplib.html)
- [OWASP – Keylogging Attack](https://owasp.org/)
