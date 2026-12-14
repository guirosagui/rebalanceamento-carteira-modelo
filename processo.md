# Processo — rebalanceamento por aportes

O método em uma frase: a alocação-alvo manda, o aporte corrige, e a
venda quase nunca entra. Em vez de vender o que passou do ideal para
comprar o que falta, o dinheiro novo vai para onde falta, até a carteira
voltar à proporção combinada.

Todos os números deste documento são exemplos fictícios e redondos,
marcados como exemplo. Nenhum percentual, valor ou ativo aqui é a
estratégia de ninguém.

## Conceitos

- **Carteira** — o conjunto de posições que entra no método. Reserva de
  emergência fica fora; previdência entra, no bloco definido no setup.
- **Bloco** — um grupo de ativos com um percentual-alvo na carteira.
  Exemplo fictício: bloco A com alvo de 50%, bloco B com 30%, bloco C
  com 20%.
- **Desvio** — a diferença entre o ideal e o real, medida de dois
  jeitos: em pontos percentuais (real menos alvo) e em valor (quanto
  falta ou sobra, na moeda de quem opera). As duas medidas importam: um
  desvio pequeno em percentual pode ser grande em valor numa carteira
  grande, e o aporte decide em valor.
- **Falta** — desvio negativo em valor: quanto aquele bloco ou ativo
  precisaria receber para atingir o alvo, mantido o total da carteira.
  Como o aporte aumenta o total, a conta exata considera o total depois
  do aporte.
- **Posição legada** — ativo de uma fase anterior, acima ou fora do
  ideal, que quem opera decidiu não vender só para rebalancear.
- **Banda de tolerância** — o desvio aceitável sem correção prioritária,
  definido no setup em pontos percentuais ou em percentual relativo.

## A rodada, passo a passo

### 1. Ler as posições e conferir o total

Ler as posições pela fonte combinada e somar a carteira. Antes de
qualquer conta, conferir: o total bate com a soma das posições? Alguma
posição ficou fora, duplicada ou com preço defasado? Cotação velha
distorce o desvio; se a fonte estiver defasada, declarar isso no
relatório em vez de calcular em silêncio.

### 2. Calcular o desvio por bloco e por ativo

Para cada bloco e cada ativo: percentual real, percentual-alvo, desvio
em pontos percentuais e falta ou sobra em valor. Exemplo fictício, com
carteira de 100.000 e aporte de 5.000 a caminho:

| Bloco (exemplo) | Alvo | Real | Desvio | Falta p/ o alvo* |
|---|---|---|---|---|
| A | 50% | 55% | +5 p.p. | — (sobra) |
| B | 30% | 27% | −3 p.p. | 4.500 |
| C | 20% | 18% | −2 p.p. | 3.000 |

\* Considerando o total depois do aporte (105.000): B precisaria ir a
31.500 e está em 27.000; C precisaria ir a 21.000 e está em 18.000.

### 3. Aplicar as bandas

Bloco dentro da banda de tolerância não é prioridade de correção: o
aporte segue a regra normal. Bloco fora da banda, para baixo, vira o
destino preferencial. Banda não é desculpa para ignorar desvio crescente
rodada após rodada: se o mesmo bloco encosta no limite sempre, a banda
ou o alvo precisam ser revistos por quem opera.

### 4. Recomendar o destino do aporte

A regra padrão: **aportar preferencialmente num único ativo por vez, o
de maior falta dentro da estratégia.**

- Primeiro o bloco: entre os blocos elegíveis, o de maior falta em valor
  (respeitadas as bandas e os blocos que quem opera trata por fora).
- Depois o ativo: dentro do bloco, o ativo de maior falta em relação ao
  alvo dele. Se o bloco não tem alvo por ativo, vale a ordem ou o
  critério registrado no setup.
- Um ativo só por aporte simplifica a execução, reduz custo e erro, e
  concentra a correção onde ela faz mais diferença. Dividir só quando a
  falta do primeiro for menor que o aporte, ou quando quem opera definir
  outra regra.
- A recomendação vem com a conta mostrada: desvio antes, valor do
  aporte, desvio esperado depois. Quem opera decide; a IA não executa.

### 5. Posição legada não se vende para rebalancear

Ativo legado acima do ideal não recebe aporte novo e não é vendido só
para corrigir proporção — vender pode gerar imposto, custo e uma decisão
que quem opera não quer tomar por causa de um desvio. Para-se de aportar
nele e os aportes nos demais blocos diluem a participação dele com o
tempo. Se um dia quem opera decidir vender, é decisão dele, registrada
como decisão, não como rotina do método.

### 6. Reserva de emergência fica separada

A reserva não entra no denominador da carteira, não conta como bloco de
renda fixa e não é fonte de aporte. Se a reserva estiver abaixo do
tamanho-alvo definido no setup, a rodada aponta isso antes de recomendar
aporte na carteira — completar a reserva pode vir primeiro, conforme a
regra de quem opera. Misturar reserva com carteira faz os dois números
mentirem: a carteira parece mais conservadora do que é, e a reserva
parece investida quando deveria estar disponível.

### 7. Previdência conta dentro da alocação

Previdência não é um mundo à parte: ela ocupa espaço num bloco — em
geral, o bloco cuja natureza ela mais se aproxima, conforme definido no
setup — e o aporte nela segue a regra registrada (valor reservado ao
longo do ano, aporte mensal, ou o que quem opera definir). Ao calcular o
desvio, a posição de previdência entra no bloco dela; ao recomendar o
aporte, o que já está reservado para a previdência não é contado duas
vezes como caixa livre.

### 8. Conferência depois do aporte

Depois que quem opera executa, a rodada fecha conferindo: o valor que
saiu é o valor que entrou? A posição nova aparece na fonte? O desvio
depois ficou como o esperado na recomendação? Diferença entre o esperado
e o real — taxa, câmbio, preço de execução, cotização em dias úteis — é
registrada, não escondida. A próxima rodada parte do real conferido, não
do planejado.

## Autonomia graduada

- **Acompanhado** — a IA calcula e recomenda mostrando a conta; quem
  opera aprova cada recomendação e executa.
- **Por rodada** — a IA prepara a rodada inteira (leitura, desvio,
  recomendação) e quem opera aprova o pacote.
- **Monitoramento** — a IA acompanha o desvio na frequência combinada e
  só chama quem opera quando um bloco sai da banda ou quando é hora do
  aporte.

Em nenhum nível a IA compra, vende ou faz câmbio. Autonomia aqui é sobre
calcular, monitorar e registrar — a execução e a estratégia são sempre
de quem opera. Desvio muito fora do esperado, posição que não bate com a
fonte ou recomendação que exigiria vender interrompem a rodada e sobem
para quem opera, em qualquer nível.

## Registro de decisões

Mudança de alvo, de bloco, de banda ou de regra de aporte é decisão de
quem opera e vira registro em `decisoes/`, com data, contexto, decisão e
consequência. A IA não muda a estratégia por conta própria nem trata
correção pontual como regra nova sem registrar. O histórico de decisões
é o que permite, meses depois, distinguir disciplina de improviso.
