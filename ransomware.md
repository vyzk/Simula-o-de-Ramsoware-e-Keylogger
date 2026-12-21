# 🔐 Estudo Aprofundado: Ransomware

## O que é

Ransomware é uma categoria de malware que **nega o acesso da vítima aos seus próprios dados ou sistema**, geralmente por meio de criptografia, e exige um pagamento (o "resgate") para a restauração do acesso. Existem também variantes de "leakware" ou "dupla extorsão", em que, além de criptografar, o atacante ameaça publicar os dados roubados.

## Ciclo de vida de um ataque real (visão geral)

1. **Acesso inicial**: phishing, exploração de vulnerabilidade, credenciais vazadas ou RDP exposto.
2. **Execução e persistência**: o malware se instala e garante que continue rodando após reinícios.
3. **Movimentação lateral**: em ambientes corporativos, o atacante tenta se espalhar para outras máquinas e servidores.
4. **Criptografia dos dados**: arquivos são cifrados com chaves geradas pelo próprio malware.
5. **Nota de resgate**: um arquivo de texto (ou alteração do papel de parede) informa a vítima sobre o ataque e as instruções de pagamento.
6. **Extorsão (opcional)**: ameaça de vazamento de dados sensíveis caso o resgate não seja pago.

## Conceitos técnicos estudados

- **Criptografia simétrica** (ex.: Fernet, baseada em AES): uma única chave cifra e decifra os dados. É rápida e eficiente — por isso é a escolha natural de atacantes que precisam cifrar grandes volumes de arquivos rapidamente.
- **Gestão de chaves**: em um ataque real, a chave de decriptação normalmente não fica na máquina da vítima; ela é mantida pelo atacante (ou gerada a partir de uma chave mestra do atacante), o que impede a vítima de reverter o processo sozinha.
- **Nota de resgate**: tipicamente é apenas um arquivo de texto simples, sem nenhuma sofisticação técnica — seu papel é puramente de comunicação/intimidação.

## Por que isso funciona (do ponto de vista do atacante)

- A criptografia moderna é, na prática, inquebrável por força bruta em tempo hábil sem a chave correta.
- Vítimas sem backup ficam reféns, pois a única forma "rápida" de recuperar os dados é obtendo a chave do atacante.
- O pagamento costuma ser exigido em criptomoedas, dificultando o rastreamento.

## Reflexões e aprendizados

- A mesma tecnologia (criptografia simétrica) usada para proteger dados legítimos (bancos, mensageria, HTTPS) é a que sustenta o ataque — o problema não é a ferramenta, e sim o **uso não autorizado**.
- **Nunca se deve pagar resgates** como recomendação geral: não há garantia de recuperação dos dados, e o pagamento financia novos ataques.
- A defesa mais eficaz e barata contra ransomware continua sendo **backup atualizado, testado e desconectado da rede principal**.

## Referências
- [Documentação da biblioteca `cryptography`](https://cryptography.io/)
- [CISA – Guia de Defesa contra Ransomware (StopRansomware)](https://www.cisa.gov/stopransomware)
