# Skill de Rebalanceamento de Carteira de Investimentos


> **Aviso:** esta skill é um método de organização e cálculo, com fins
> educacionais. Não é recomendação de investimento, consultoria ou
> análise de valores mobiliários, e não indica produto, ativo ou
> instituição. A estratégia e a alocação-alvo são responsabilidade de
> quem opera — sozinho ou com um consultor credenciado — e toda
> decisão de compra, venda e câmbio é de quem opera.

Skill para uma IA acompanhar uma carteira de investimentos e recomendar
para onde vai cada aporte: método, regras, processo e guia de
instalação. Este repositório guarda apenas instruções e regras — nenhum
dado pessoal, saldo, posição ou ativo de ninguém. Os dados vivem fora
daqui, na planilha e na memória privada de quem usa a skill.

A skill é o pacote transferível. O agente é a IA que a executa com
memória de quem opera, acesso aos dados, ferramentas, rotina e um nível
de autonomia combinado.

## Como funciona

1. A alocação-alvo é definida por quem opera — sozinho ou com o seu
   consultor. A skill não escolhe estratégia: ela mede o desvio entre o
   ideal e o real e direciona os aportes para corrigi-lo.
2. A carteira é organizada em blocos (por exemplo: renda fixa, ações
   locais, ações globais, alternativos — os blocos são de quem opera).
   Cada ativo pertence a um bloco, e cada bloco tem um percentual-alvo.
3. A cada aporte, a IA calcula o desvio de cada bloco e de cada ativo
   em percentual e em valor, e recomenda aportar preferencialmente num
   único ativo: o de maior falta dentro da estratégia.
4. Rebalancear é feito com dinheiro novo, não com venda: posição legada
   acima do ideal não é vendida só para rebalancear — para-se de aportar
   nela e o tempo, com os aportes nos demais, ajusta a proporção.
5. Reserva de emergência fica separada da carteira: não entra no cálculo
   de desvio nem é fonte de aporte. Previdência faz parte da alocação e
   conta dentro do bloco que quem opera definir para ela.
6. A IA recomenda; quem opera executa compra, venda e câmbio. Cada
   decisão que muda o método vira um registro em `decisoes/`.

## Como começar

Entregue este repositório à sua IA de preferência e cole este prompt:

> Quero adotar a skill de rebalanceamento de carteira deste repositório:
> https://github.com/guirosagui/rebalanceamento-carteira-modelo
>
> Leia estes documentos antes de começar (versão web, legível online):
> - Visão geral: https://guirosagui.github.io/rebalanceamento-carteira-modelo/
> - README: https://guirosagui.github.io/rebalanceamento-carteira-modelo/README.html
> - AGENTS.md: https://guirosagui.github.io/rebalanceamento-carteira-modelo/AGENTS.html
> - skill.md: https://guirosagui.github.io/rebalanceamento-carteira-modelo/skill.html
> - setup.md: https://guirosagui.github.io/rebalanceamento-carteira-modelo/setup.html
> - processo.md: https://guirosagui.github.io/rebalanceamento-carteira-modelo/processo.html
>
> Depois conduza o setup comigo, passo a passo: minha alocação-alvo,
> os blocos da carteira, onde ficam minhas posições e qual é a regra do
> meu aporte. Não presuma estratégia, ativo nem valor — pergunte, e não
> recomende produto. Começamos no nível de autonomia acompanhado: você
> calcula e recomenda, eu decido e executo.

## Arquivos

- [`processo.md`](processo.md) — o processo completo: leitura das
  posições, cálculo de desvio ideal versus real, bandas de tolerância,
  regra do aporte num único ativo, posição legada, reserva separada,
  previdência na alocação e conferência antes e depois
- [`skill.md`](skill.md) — o que é a skill, como ela se diferencia do
  agente que a executa, os passos e o que falta para outra pessoa adotar
- [`setup.md`](setup.md) — guia de instalação: alocação-alvo, blocos,
  inventário de posições, regra de aporte, bandas e primeira rodada
  acompanhada
- [`decisoes/`](decisoes/) — registro de decisões do método, com contexto e justificativa
- [`AGENTS.md`](AGENTS.md) — instruções para a IA que for executar a skill
