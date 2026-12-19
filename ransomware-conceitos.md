# 🔐 Ransomware — Como funciona, na teoria

> Este documento explica o **conceito** por trás de um ransomware simulado,
> com base no estudo prático realizado. O objetivo é entender a lógica do
> ataque, não fornecer um script pronto para uso.

## O que é

Ransomware é um tipo de malware que **torna os dados de uma vítima
inacessíveis** (geralmente através de criptografia) e depois cobra um
pagamento ("resgate") em troca da forma de recuperá-los.

## A lógica, em linguagem simples

Um ransomware simulado como o estudado neste projeto segue, em geral, este
fluxo:

1. **Geração de uma chave secreta** — um valor aleatório que funciona como
   uma "senha mestra". Sem ela, não é possível reverter o processo.
2. **Transformação do conteúdo do arquivo** — o programa lê o conteúdo
   original de um arquivo e o transforma usando essa chave, de um jeito
   **reversível apenas por quem possui a chave** (isso é, por definição,
   criptografia simétrica).
3. **Substituição do arquivo original** pelo conteúdo transformado — a
   vítima perde acesso ao conteúdo legível.
4. **Exibição de uma mensagem de "resgate"** — informando que os arquivos
   foram afetados e pedindo algo em troca da chave de recuperação.
5. (No sentido inverso) **Com a chave correta**, é possível desfazer a
   transformação e recuperar o conteúdo original.

## O que foi testado no laboratório

Para estudar esse comportamento foram criados **arquivos de teste
fictícios** (texto simples, sem dados reais sensíveis), e um script em
Python (usando a biblioteca `cryptography`, módulo `Fernet`) foi executado
sobre eles em ambiente local e isolado, apenas para observar:

- Como o conteúdo de um arquivo de texto legível se torna ilegível após a
  transformação;
- Como a chave gerada é o único elemento que permite reverter o processo;
- Como uma mensagem de "resgate" poderia ser construída na sequência.

**Não há, neste repositório, um script funcional de ransomware.** O código
completo não é publicado — apenas evidências visuais (capturas de tela) do
processo de estudo, e a explicação conceitual acima.

| Evidência | O que mostra |
|---|---|
| `images/01-arquivo-teste-senhas-conteudo-original.png` | Conteúdo original e legível de um arquivo de teste fictício, antes de qualquer transformação |
| `images/02-arquivo-teste-dados-confidenciais-original.png` | Outro arquivo de teste fictício, também com conteúdo legível original |
| `images/03-script-ransomware-estrutura-e-execucao.png` | Estrutura geral do script estudado (geração/carregamento de chave, leitura de arquivo) e execução via terminal |
| `images/04-arquivo-apos-execucao-conteudo-transformado.png` | Conteúdo de um arquivo de teste após a transformação — ilegível sem a chave |

## Por que isso é perigoso na vida real

- A transformação costuma ser **matematicamente impossível de reverter sem
  a chave**, mesmo com grande poder computacional.
- Ransomwares reais frequentemente **se espalham automaticamente** pela
  rede (via compartilhamentos, e-mails, vulnerabilidades não corrigidas) e
  atingem muitos arquivos/máquinas de uma vez.
- Alguns também **exfiltram os dados antes de bloquear** (dupla extorsão):
  ameaçam publicar os dados além de pedir resgate.
- Pagar o resgate **não garante** a recuperação dos dados e financia o
  crime organizado.

## Como se defender (resumo — detalhes em `defesa-e-mitigacao.md`)

- Backups frequentes, **offline/imutáveis** e testados;
- Antivírus/EDR atualizado com detecção comportamental;
- Patches de segurança em dia;
- Permissões de usuário restritas (princípio do menor privilégio);
- Treinamento para reconhecer phishing (vetor de entrada mais comum).
