# Setup da skill — guia de instalação

O setup é a etapa em que a skill genérica é instalada para uma carteira
específica, na IA que quem opera escolher. Ele é conduzido pela IA, em
conversa com quem vai operar, e termina com a primeira rodada
acompanhada. Nada do que é definido aqui vai para este repositório:
alocação-alvo, posições e valores vivem na memória privada daquela
pessoa e na planilha dela.

## 1. Alocação-alvo — a estratégia vem de fora

A primeira pergunta não é sobre ativos: é sobre a estratégia que quem
opera já tem, definida por ele ou pelo consultor dele. A IA registra, não
propõe:

- Quais são os blocos da carteira e o percentual-alvo de cada um. Os
  percentuais somam 100% da carteira — reserva de emergência fora.
- Dentro de cada bloco, quais ativos o compõem e, se houver, o
  percentual-alvo de cada ativo.
- Quais blocos ou ativos estão fora da regra automática de aporte, se
  houver — por exemplo, uma posição que quem opera trata por fora e só
  rebalanceia quando decidir.
- Se algum bloco tem alvo que muda com o tempo (por idade, fase de vida
  ou calendário), qual é a regra de mudança e quando ela vale.

Se quem opera não tem alocação-alvo, o setup para aqui: definir
estratégia é trabalho dele, sozinho ou com um consultor. A skill começa
quando a estratégia existe.

## 2. Inventário de posições e fonte de dados

Quem opera diz onde a carteira está — corretoras, bancos, previdência,
custódias no exterior — e por qual fonte as posições vão chegar:
planilha própria, extrato exportado, print, agregador somente leitura ou
outra ferramenta. A fonte é escolha de quem opera; o processo é o mesmo.

- Acesso somente de leitura onde basta ler; credenciais nunca ficam em
  arquivo nem em conversa.
- Cada posição é mapeada para um bloco, em privado. Ativo que não cabe em
  bloco nenhum é sinal de estratégia incompleta, não de chute: pergunta-se
  a quem opera onde ele entra, ou se fica fora da carteira do método.
- Posição legada — ativo herdado de uma fase anterior, que quem opera não
  compraria hoje mas também não quer vender — é marcada como tal no
  inventário, para a regra do aporte tratá-la do jeito certo.

## 3. Reserva de emergência e previdência

- **Reserva de emergência** é definida em valor ou em meses de custo de
  vida, fica separada da carteira e fora do cálculo de desvio. O setup
  registra onde ela está e qual é o tamanho-alvo; completar a reserva
  pode ser prioridade antes de aportar na carteira, se quem opera assim
  definir.
- **Previdência** faz parte da alocação: o setup registra em qual bloco
  ela conta e qual é a regra do aporte nela — por exemplo, um valor
  reservado ao longo do ano para um aporte anual, ou um aporte mensal
  fixo. O benefício tributário, quando existir, é parâmetro de quem
  opera, não promessa da skill.

## 4. Regra do aporte e bandas de tolerância

- Quanto entra, com que frequência, e de onde sai o dinheiro do aporte.
- A regra padrão: aportar preferencialmente num único ativo por vez, o
  de maior falta dentro da estratégia. Quem opera pode ajustar — por
  exemplo, dividir quando a falta de dois ativos for parecida.
- Bandas de tolerância: quanto desvio, em pontos percentuais ou em
  percentual relativo ao alvo, é aceitável antes de o aporte ser
  direcionado para corrigir. Dentro da banda, o aporte segue a regra
  normal; fora dela, a correção vira prioridade.
- O que fazer quando o aporte não cabe numa falta só, ou quando sobra
  caixa esperando destino.

## 5. Planilha e memória privada

Registrar, fora deste repositório: alocação-alvo, blocos, posições,
mapeamento ativo-bloco, marcas de posição legada, reserva, regra de
aporte, bandas e nível de autonomia. A planilha de quem opera é a fonte
dos números; a IA lê, calcula e propõe, sem reescrever posição por conta
própria.

## 6. Primeira rodada acompanhada

O setup termina rodando, não configurando: a primeira rodada segue o
`processo.md` no nível acompanhado — leitura das posições, cálculo de
desvio por bloco e por ativo, recomendação de destino do aporte com a
conta mostrada, decisão de quem opera e conferência depois da execução.
É nessa rodada que a estrutura encontra a realidade: bloco mal desenhado,
ativo sem lugar e banda mal calibrada aparecem, e cada correção que
mudar uma regra vira registro em `decisoes/`.

## 7. Rotina

Combinar a frequência: a cada aporte, mensal, ou quando o desvio sair da
banda. A rotina calcula, recomenda e reporta; executar compra, venda e
câmbio é sempre de quem opera, em qualquer nível de autonomia.
