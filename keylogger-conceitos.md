# ⌨️ Keylogger — Como funciona, na teoria

> Este documento explica o **conceito** por trás de um keylogger simulado,
> com base no estudo prático realizado. O objetivo é entender a lógica da
> captura de teclado, não fornecer um script pronto para uso.

## O que é

Um keylogger é um programa que **intercepta e registra as teclas digitadas**
pelo usuário, geralmente sem que ele perceba. É uma das formas mais simples
e eficazes de roubo de credenciais (senhas, números de cartão, mensagens
privadas), porque captura a informação **antes mesmo de ela ser criptografada**
pelo aplicativo de destino (ex: antes de o navegador enviar a senha pelo
HTTPS).

## A lógica, em linguagem simples

1. **"Ouvir" o teclado do sistema operacional** — o programa se registra
   junto ao sistema para ser avisado toda vez que uma tecla é pressionada,
   antes (ou junto com) o aplicativo que normalmente a receberia.
2. **Classificar o tipo de tecla**:
   - Teclas "normais" (letras, números, símbolos) têm um caractere direto
     e podem ser gravadas tal como aparecem.
   - Teclas "especiais" (espaço, enter, tab, backspace, shift, ctrl, alt,
     esc) **não têm um caractere textual próprio** — precisam de um
     tratamento separado para serem representadas de forma legível no log
     (ex: registrar `[ESC]` em vez de um caractere inexistente).
3. **Gravar tudo em um arquivo de log** (ou em memória), continuamente, em
   segundo plano.
4. *(Em versões mais avançadas, não implementadas aqui)* — técnicas de
   persistência (rodar automaticamente ao iniciar o sistema), ofuscação do
   processo para dificultar detecção, e envio automático do log para um
   destino remoto (e-mail, servidor, etc.).

## O que foi testado no laboratório

Foi estudada a estrutura de um script em Python usando a biblioteca
`pynput`, observando:

- Como o evento de pressionar uma tecla é capturado (`on_press`);
- Como teclas normais e especiais precisam de tratamentos diferentes no
  código, já que nem toda tecla tem um caractere direto;
- Como esses dados seriam acumulados em um arquivo `log.txt`.

**Não há, neste repositório, um script funcional de keylogger.** Não foram
implementadas (nem são documentadas aqui) as partes que tornariam o
programa furtivo ou capazes de enviar os dados capturados automaticamente —
são justamente os componentes que transformam um exercício conceitual em
uma ferramenta de espionagem real.

| Evidência | O que mostra |
|---|---|
| `images/05-script-keylogger-estrutura-mapeamento-teclas.png` | Trecho do script estudado, mostrando o mapeamento de teclas especiais e o início da função que trata cada tecla pressionada |

## Por que isso é perigoso na vida real

- Captura a informação **na origem**, antes de qualquer proteção do
  aplicativo (criptografia de rede, autenticação de dois fatores no
  momento da digitação, etc.);
- Pode ser distribuído disfarçado de outro programa (engenharia social);
- Em versões reais, costuma incluir **envio automático e silencioso** dos
  dados capturados, e técnicas para **dificultar sua detecção e remoção**;
- Pode capturar não só senhas, mas conversas inteiras, documentos digitados,
  e qualquer informação sensível.

## Como se defender (resumo — detalhes em `defesa-e-mitigacao.md`)

- Antivírus/EDR com detecção comportamental (muitos keyloggers usam
  técnicas conhecidas de interceptação de teclado);
- Autenticação multifator (reduz o dano de uma senha capturada);
- Gerenciadores de senha com preenchimento automático (menos digitação
  manual de senhas);
- Evitar instalar software de fontes não confiáveis;
- Monitorar processos e conexões de rede incomuns.
