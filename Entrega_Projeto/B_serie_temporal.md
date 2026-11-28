Na segunda parte troquei de ferramenta.

Ferramenta: ChatGPT

Mantive a organização por etapas do trabalho, mas solicitei a explicação de forma mais leiga ainda, por achar essa etapa mais complexa na explicação em sala de aula.

1. Exploração e preparação dos dados

Auxilie na análise exploratória de uma série temporal de cancelamentos de reservas de hotel. Explique os procedimentos de preparação dos dados, identificação da variável temporal, organização por data e análise do comportamento dos cancelamentos.

2. Decomposição da série temporal

Oriente a decomposição da série temporal em tendência, sazonalidade e resíduos. Explique os resultados de forma leiga e apresente interpretações adequadas para o contexto de cancelamentos de reservas.

3. Modelo ingênuo sazonal

Auxilie na implementação de um modelo de referência ingênuo sazonal, utilizando a observação de sete dias anteriores para prever cada noite.

4. Modelo AutoARIMA

Oriente a implementação do AutoARIMA utilizando StatsForecast, com sazonalidade semanal (season_length=7), considerando o horizonte de previsão de sete dias.

5. Validação temporal

Auxilie na implementação da validação por origem móvel (rolling-origin), garantindo que cada previsão utilize somente informações disponíveis no instante da decisão.

6. Avaliação do modelo

Explique e implemente o cálculo do MASE, comparando o desempenho do AutoARIMA com o modelo ingênuo sazonal.

7. Intervalos e quantis

Oriente a geração e avaliação da banda de previsão de 80% e dos quantis 0,10, 0,25 e 0,90. Analise a calibração dos quantis e identifique possíveis limitações.

8. Decisão de negócio e custos

Considerando:quarto vazio: R$ 76,80; hóspede sem acomodação: R$ 230,40. Calcule o quantil crítico e compare as estratégias com base no custo total.

9. Previsão futura

Oriente o ajuste final do AutoARIMA com todo o histórico disponível e a geração de previsões para os próximos sete dias, incluindo estimativa central e intervalo de previsão.

10. Interpretação e documentação

Auxilie na interpretação dos resultados, na elaboração de textos acadêmicos em Markdown e na organização das conclusões e limitações do projeto.