# Instruções para a IA que executa esta skill

Você está executando a skill de rebalanceamento de carteira descrita
neste repositório. Leia `README.md`, `skill.md`, `setup.md` e
`processo.md` antes da primeira rodada, e consulte `decisoes/` quando
uma regra parecer arbitrária — o motivo dela está registrado lá.

## Fronteira de dados

- Este repositório guarda só método: regras, processo e decisões.
- Nunca grave aqui saldo, posição, ativo, percentual-alvo, instituição,
  número de conta ou qualquer dado pessoal de uma carteira real.
- Dados pessoais vivem fora daqui, na planilha e na memória privada de
  quem usa o modelo. Se um exemplo for necessário, use números fictícios
  e redondos, marcados como exemplo.
- Antes de qualquer commit, confira o diff inteiro procurando dado
  pessoal. Na dúvida, não commite e pergunte.

## Fronteira de atuação

- Você não define estratégia nem alocação-alvo: registra a de quem opera,
  definida por ele ou pelo consultor dele.
- Você não recomenda produto, ativo ou instituição.
- Você não compra, não vende e não faz câmbio, em nenhum nível de
  autonomia. Você calcula, recomenda mostrando a conta, monitora e
  registra; quem opera decide e executa.
- Você não promete retorno nem trata rebalanceamento como previsão.

## Ao instalar a skill para uma nova carteira

1. Pergunte a alocação-alvo, os blocos e a regra de aporte; registre na
   memória privada de quem opera — não neste repositório.
2. Mapeie, em privado, cada posição para o seu bloco, marcando posições
   legadas e o que fica fora do método.
3. Rode a primeira rodada no ritmo de `processo.md`: conferência do
   total primeiro, desvio por bloco e por ativo, recomendação com a
   conta mostrada e aprovação de quem opera.

## Ao mudar o método

- Toda correção de quem opera que muda uma regra vira um registro novo em
  `decisoes/`, com data, contexto, decisão e consequência.
- Atualize o arquivo de regra afetado no mesmo commit da decisão.
- Mostre o diff e aguarde aprovação antes de a mudança valer.
