# 🧪 Estudo de Malwares Simulados: Ransomware e Keylogger

Projeto do bootcamp **DIO** sobre segurança ofensiva: estudo prático e
conceitual de **Ransomware** e **Keylogger** simulados em Python, realizado
em **ambiente 100% controlado e isolado**, com fins exclusivamente
educacionais.

> ⚠️ **Aviso ético e importante sobre este repositório**
> Este projeto documenta o **estudo e a compreensão conceitual** de como
> ransomware e keyloggers funcionam. **Não publico aqui código funcional
> pronto para execução** desses malwares — apenas explicações conceituais,
> pseudocódigo de alto nível e evidências visuais (capturas de tela) do
> processo de aprendizado, feito localmente em ambiente isolado, com
> arquivos de teste fictícios. Reproduzir esse tipo de ferramenta fora de
> um ambiente autorizado e controlado é crime (Lei nº 12.737/2012 — Lei
> Carolina Dieckmann, e dispositivos do Código Penal sobre invasão de
> dispositivo informático).

---

## 📑 Sumário

- [Objetivo](#-objetivo)
- [Ambiente de testes](#-ambiente-de-testes)
- [Estrutura do repositório](#-estrutura-do-repositório)
- [1. Ransomware simulado](#1-ransomware-simulado)
- [2. Keylogger simulado](#2-keylogger-simulado)
- [3. Reflexão sobre defesa](#3-reflexão-sobre-defesa)
- [Por que o código completo não está aqui](#-por-que-o-código-completo-não-está-aqui)
- [Conclusão](#-conclusão)
- [Referências](#-referências)

---

## 🎯 Objetivo

Compreender, na prática, como dois tipos comuns de malware funcionam —
ransomware (sequestro de dados) e keylogger (captura de teclado) — para
entender melhor como se defender deles.

## 🧪 Ambiente de testes

- **Local**: máquina pessoal, pasta isolada de testes (`teste_files/`), sem
  conexão com sistemas de produção ou dados reais;
- **Ferramenta**: VS Code + Python;
- **Dados**: arquivos de teste **fictícios**, criados especificamente para
  este exercício (nenhum dado real sensível foi utilizado);
- **Bibliotecas estudadas**: `cryptography` (módulo `Fernet`, para o estudo
  de criptografia simétrica) e `pynput` (para o estudo de captura de
  eventos de teclado).

## 📂 Estrutura do repositório

```
malware-simulado-estudo/
├── README.md                              # este arquivo
├── docs/
│   ├── ransomware-conceitos.md            # explicação conceitual + evidências
│   ├── keylogger-conceitos.md             # explicação conceitual + evidências
│   └── defesa-e-mitigacao.md              # reflexão aprofundada sobre defesa
└── images/
    ├── 01-arquivo-teste-senhas-conteudo-original.png
    ├── 02-arquivo-teste-dados-confidenciais-original.png
    ├── 03-script-ransomware-estrutura-e-execucao.png
    ├── 04-arquivo-apos-execucao-conteudo-transformado.png
    └── 05-script-keylogger-estrutura-mapeamento-teclas.png
```

---

## 1. Ransomware simulado

📄 Documentação completa: [`docs/ransomware-conceitos.md`](docs/ransomware-conceitos.md)

**Resumo do que foi estudado:** como um script usando criptografia simétrica
(biblioteca `Fernet`) pode gerar uma chave, transformar o conteúdo de um
arquivo de forma reversível apenas por quem possui essa chave, e como essa
mecânica é a base de um ataque de ransomware real (seguida de uma mensagem
de "resgate" pedindo algo em troca da chave).

| Antes | Depois |
|---|---|
| ![Arquivo original 1](images/01-arquivo-teste-senhas-conteudo-original.png) | ![Arquivo transformado](images/04-arquivo-apos-execucao-conteudo-transformado.png) |
| Conteúdo legível de um arquivo de teste fictício | Conteúdo do mesmo tipo de arquivo após a transformação — ilegível sem a chave |

![Arquivo original 2](images/02-arquivo-teste-dados-confidenciais-original.png)
![Estrutura do script e execução](images/03-script-ransomware-estrutura-e-execucao.png)

## 2. Keylogger simulado

📄 Documentação completa: [`docs/keylogger-conceitos.md`](docs/keylogger-conceitos.md)

**Resumo do que foi estudado:** como um programa pode "ouvir" eventos de
teclado do sistema operacional, diferenciar teclas normais de teclas
especiais (espaço, enter, backspace, teclas de atalho), e registrar tudo
em um arquivo de log — a base conceitual de um keylogger.

![Estrutura do keylogger](images/05-script-keylogger-estrutura-mapeamento-teclas.png)

## 3. Reflexão sobre defesa

📄 Documentação completa: [`docs/defesa-e-mitigacao.md`](docs/defesa-e-mitigacao.md)

Resumo das camadas de defesa discutidas: **prevenção** (conscientização,
patches, menor privilégio), **detecção** (antivírus/EDR comportamental,
sandboxing, monitoramento de rede), **contenção** (firewall, segmentação,
isolamento rápido) e **recuperação** (backups 3-2-1 testados, nunca pagar
resgate como primeira opção). Detalhes completos no documento linkado.

---

## ❓ Por que o código completo não está aqui

Decisão consciente deste projeto: documentar o **entendimento** de como
esses malwares funcionam, sem publicar um script pronto para rodar. A
diferença entre "entender o mecanismo" e "distribuir a ferramenta" é
exatamente o que separa um exercício educacional responsável de um recurso
que poderia ser usado para causar dano real — e é esse o critério usado
para decidir o que entra neste repositório.

---

## ✅ Conclusão

Este estudo mostrou como dois tipos de malware bastante diferentes em
objetivo — ransomware (sequestro de dados) e keylogger (espionagem
silenciosa) — compartilham um ponto em comum: ambos exploram a confiança
do usuário em algum momento (abrir um anexo, instalar um programa) para
conseguir executar. Entender a mecânica técnica por trás deles reforça por
que a defesa eficaz combina camadas técnicas (antivírus, backups, MFA) com
conscientização humana — a camada mais explorada e, ao mesmo tempo, a mais
barata de fortalecer.

## 📚 Referências

- [Python – Documentação Oficial](https://docs.python.org/3/)
- [Cryptography (Fernet)](https://cryptography.io/)
- [pynput – Biblioteca de Captura de Teclado](https://pypi.org/project/pynput/)
- [smtplib – Envio de E-mails com Python](https://docs.python.org/3/library/smtplib.html)
- [Lei nº 12.737/2012 (Lei Carolina Dieckmann)](https://www.planalto.gov.br/ccivil_03/_ato2011-2014/2012/lei/l12737.htm)

---

*Projeto desenvolvido como parte do desafio de código da [DIO](https://www.dio.me/) —
estudo exclusivamente educacional, em ambiente isolado, sem dados reais e
sem distribuição de código funcional de malware.*
