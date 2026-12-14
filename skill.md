# A skill de rebalanceamento de carteira


> **Aviso:** esta skill é um método de organização e cálculo, com fins
> educacionais. Não é recomendação de investimento, consultoria ou
> análise de valores mobiliários, e não indica produto, ativo ou
> instituição. A estratégia e a alocação-alvo são responsabilidade de
> quem opera — sozinho ou com um consultor credenciado — e toda
> decisão de compra, venda e câmbio é de quem opera.

Este repositório guarda uma **skill**: o pacote transferível de método,
regras, processo e setup que ensina uma IA a acompanhar uma carteira de
investimentos e recomendar para onde vai cada aporte.

A skill, sozinha, não é um agente. O **agente** é a IA que a executa
quando junta quatro coisas: as instruções daqui, acesso às ferramentas
de quem opera, a memória privada daquela carteira e um nível de
autonomia combinado. Sem memória, ferramentas e rotina, há uma IA
seguindo a skill manualmente; com elas, a skill passa a operar como
parte de um agente.

## O que a skill faz — e o que ela não faz

Faz:

- Medir o desvio entre a alocação-alvo e a alocação real, por bloco e
  por ativo, em percentual e em valor.
- Recomendar o destino de cada aporte: preferencialmente um único
  ativo, o de maior falta dentro da estratégia.
- Registrar decisões e conferir o resultado depois do aporte.

Não faz:

- Não define estratégia nem alocação-alvo. Isso é de quem opera, sozinho
  ou com o seu consultor. A skill executa a estratégia que recebe.
- Não recomenda produto, ativo ou instituição. Ela trabalha com os
  ativos que quem opera já escolheu.
- Não compra, não vende e não faz câmbio. A IA recomenda; quem opera
  executa, nos canais dele, com as credenciais dele.
- Não promete retorno. Rebalanceamento é disciplina de proporção, não
  previsão de mercado.

## Os passos, e onde esta skill está

1. **Definir o trabalho** — medir desvio e recomendar o destino do
   aporte; não movimentar dinheiro nem escolher estratégia. Feito: é o
   escopo descrito no README e no `processo.md`.
2. **Escrever as instruções** — processo, regras e decisões em texto que
   qualquer IA lê. Feito: `processo.md`, `setup.md`, `decisoes/` e
   `AGENTS.md`.
3. **Dar as mãos** — conectar a fonte das posições escolhida por quem
   opera (planilha, extrato da corretora, print, agregador somente
   leitura ou outra ferramenta), com o mínimo de permissão. O caminho
   para outra pessoa conectar as próprias posições é o
   [`setup.md`](setup.md).
4. **Separar a memória privada** — alocação-alvo, posições, valores e
   mapeamentos fora das instruções, acessíveis só ao agente daquela
   carteira. Feito por desenho; o setup define o que essa memória
   precisa conter.
5. **Calibrar a autonomia** — começar acompanhado: a IA calcula e
   recomenda, quem opera decide e executa. A autonomia pode crescer no
   cálculo, no monitoramento e no registro — nunca na execução de
   compra, venda ou câmbio, que é sempre de quem opera.
6. **Criar o ciclo de aprendizado** — cada correção vira regra registrada.
   Feito: é o papel de `decisoes/`.
7. **Agendar a rotina** — o agente roda na frequência combinada (por
   exemplo, a cada aporte ou uma vez por mês) e reporta o desvio.

## O que falta para outra pessoa adotar

- Testes com outras IAs e com uma segunda carteira, para descobrir onde
  as instruções pressupõem o contexto de quem criou a skill.
- Uma planilha-modelo vazia de posições e desvio, se fizer sentido.
- Uma licença para o repositório público.

Enquanto isso não existe, a skill já opera para uma carteira: a que a
criou. O repositório é a parte transferível. Estratégia, posições,
memória privada e confiança calibrada cada pessoa constrói as suas,
com a IA que escolher.
