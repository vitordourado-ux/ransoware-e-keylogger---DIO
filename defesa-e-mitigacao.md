# 🛡️ Reflexão sobre Defesa e Mitigação

Estudar como um ataque funciona só tem valor se isso se traduzir em melhores
defesas. Abaixo, uma reflexão organizada por camada de proteção.

## 1. Prevenção (evitar a infecção)

- **Conscientização do usuário**: a maioria das infecções por ransomware e
  keylogger começa com **engenharia social** — phishing, anexos maliciosos,
  downloads de fontes não confiáveis. Treinamento recorrente é uma das
  defesas mais custo-efetivas que existem.
- **Patches e atualizações em dia**: muitos ataques exploram
  vulnerabilidades já corrigidas pelo fabricante, mas não aplicadas pela
  vítima.
- **Princípio do menor privilégio**: usuários e processos devem ter apenas
  as permissões estritamente necessárias — limita o alcance de um malware
  que conseguir executar.
- **Filtragem de e-mail e anexos**: bloquear extensões executáveis e usar
  sandboxing de anexos antes da entrega.

## 2. Detecção

- **Antivírus/EDR (Endpoint Detection and Response)** com análise
  comportamental, não apenas assinaturas — importante porque variantes
  novas de malware não têm assinatura conhecida ainda.
- **Sandboxing**: executar arquivos suspeitos em ambiente isolado antes de
  permitir que rodem no ambiente real (exatamente o tipo de ambiente usado
  neste projeto para estudo).
- **Monitoramento de comportamento anômalo**: muitos processos de
  leitura/escrita em massa de arquivos (padrão típico de ransomware
  criptografando tudo) podem ser detectados por ferramentas de monitoramento
  de sistema de arquivos.
- **Monitoramento de rede**: conexões de saída incomuns (exfiltração de
  dados por um keylogger, por exemplo) podem ser identificadas por
  firewalls com inspeção de saída e ferramentas de DLP (Data Loss
  Prevention).

## 3. Contenção e resposta

- **Firewall e segmentação de rede**: limitar a propagação lateral de um
  malware que já conseguiu infectar uma máquina.
- **Isolamento rápido de máquinas comprometidas**: desconectar da rede
  assim que houver suspeita, antes que o malware se espalhe.
- **Plano de resposta a incidentes**: ter um procedimento claro e já
  ensaiado (quem aciona, o que isolar, como comunicar) reduz drasticamente
  o tempo de reação.

## 4. Recuperação

- **Backups 3-2-1**: pelo menos 3 cópias dos dados, em 2 tipos de mídia
  diferentes, com 1 cópia fora do local (ou offline/imutável). É a defesa
  mais eficaz contra ransomware, porque torna o "sequestro" irrelevante.
- **Testar a restauração dos backups periodicamente** — um backup que nunca
  foi testado pode falhar exatamente quando for mais necessário.
- **Nunca pagar resgates como primeira opção**: não há garantia de
  recuperação, e o pagamento financia novos ataques.

## 5. Específico para keyloggers

- **Autenticação multifator (MFA)**: mesmo que a senha seja capturada, o
  segundo fator (app autenticador, biometria, chave física) impede o
  acesso.
- **Gerenciadores de senha**: reduzem a necessidade de digitar senhas
  manualmente, diminuindo a superfície de captura.
- **Teclados virtuais** em contextos de alta sensibilidade (ex: internet
  banking), já que muitos keyloggers capturam apenas eventos de teclado
  físico.

## Conclusão da reflexão

Nenhuma camada sozinha é suficiente. A defesa eficaz é sempre em
**profundidade** (defense in depth): prevenção reduz a chance de infecção,
detecção identifica rapidamente o que passar, contenção limita o dano, e
recuperação garante que o impacto final seja administrável. O fator humano
continua sendo, na prática, o elo mais explorado — por isso treinamento e
cultura de segurança são tão importantes quanto qualquer ferramenta técnica.
