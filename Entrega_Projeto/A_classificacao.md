Prompts usados: Conjunto A (classificação)

Ferramenta: Claude para a primeira etapa, anexei o PDF do trabalho extraclasse e pedi ajuda para fazê-lo, solicitando a divisão da atividade por etapas para elaboração dos códigos. 

Todos os códigos foram executados por mim no VS Code e colei as saídas de volta na conversa para verificar se estavam consistentes.

Anexei o PDF do trabalho e pedi ajuda para fazê-lo.

Escolha do problema e da base: Escolhi o dataset Hotel Booking Demand, no Kaggle; a partir dele, fui solicitando ajuda para contemplar todas as etapas exigidas no trabalho.

## Pedidos por etapa
1. "me ajude a modelo custos, limiar baseado nas cinco decisões". 
Eu escolhi o Resort Hotel e calculei a diária mediana (R$ 76,80) rodando o código elaborado pelo claude.
2. Colei a saída "40.060 reservas, 27,8% de cancelamento" fui analisando cada etapa que retornava do código gerado, não ocorreram erros.
3. Colei as saídas dos testes por coluna e decidi, com a explicação da IA, quais colunas remover, pois verifiquei que algumas passavam a existir somente após a entrada no sistema, escolhendo como data de corte do teste 01/03 2017.
4. Colei os custos dos três baselines.
5. Colei AUC, custos e a sensibilidade N = 2, 3 e 4.

Decisões com mais impacto para repassar a IA: o recorte do hotel, e as colunas mantidas e removidas.