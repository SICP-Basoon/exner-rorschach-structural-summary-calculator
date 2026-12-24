# [2026-12-24] v3.0.2 correção de erros — Correspondência entre os resultados e os dados inseridos e separação das conversas por caso

[한국어](./README.md) | [English](./README.en.md) | [日本語](./README.ja.md) | [Español](./README.es.md) | [Português (Brasil)](./README.pt-BR.md)

**Situação da atualização** · Este documento descreve as correções que preparamos em 2026-12-24. Elas ainda não foram aplicadas ao [aplicativo web](https://exner.app).

## O que conferir nos registros anteriores

Se você alterasse ou limpasse a tabela durante o cálculo do Sumário Estrutural, os resultados da tabela anterior poderiam aparecer mais tarde. Se você anotou os resultados em separado nessa situação, compare a tabela com o registro original de respostas. Depois de concluir o preenchimento, recalcule o Sumário Estrutural. Na versão corrigida, o aplicativo não exibe os resultados anteriores se você alterar os dados ou cancelar o cálculo. Continua sendo possível desfazer a limpeza da tabela.

Se uma resposta salva com um único determinante foi contabilizada como mistura por causa de um campo em branco, recalcule o protocolo na versão corrigida. Se o único determinante for `F`, a resposta conta como forma pura.

Ao abrir uma tabela salva, a versão corrigida também verifica se há códigos incompatíveis. Por exemplo, uma mesma resposta pode incluir um determinante de reflexo (`Fr` ou `rF`) e o código de par `(2)`. Outro exemplo é o uso de `ZW`, reservado a respostas globais, com uma localização diferente de `W` ou `WS`. Confira as linhas afetadas com base na resposta original e no registro do inquérito. Corrija apenas o necessário e recalcule o Sumário Estrutural. As fórmulas permanecem as mesmas. Se os seus registros não se enquadram nessas situações, não é preciso recalcular todos eles.

## O que muda nos dois assistentes de IA

- Se você fizer uma pergunta geral depois de criar uma tabela ou apagar a última resposta, o assistente de codificação não vincula automaticamente a tabela do caso anterior à pergunta. Se o assunto mudar, o assistente busca primeiro as referências relacionadas aos códigos da pergunta atual.
- Quando há várias respostas à mesma prancha, o assistente de interpretação distingue o número de respostas do número de pranchas. Se a idade da pessoa avaliada for desconhecida ou se ela tiver menos de 15 anos, os dados enviados ao assistente incluem apenas o número de critérios atendidos do `S-CON`, sem classificação do resultado.
- Se a resposta vier em branco ou o modelo se recusar a responder, o saldo de uso permanece intacto.

Os dois assistentes continuam usando o **GPT-6 Luna**. Não é preciso escolher um modelo. O assistente de codificação confere a linha preenchida ao explicar por que certos códigos são incompatíveis. Orientamos o assistente de interpretação a explicar a origem de cada valor quando a pergunta indica um número de critérios atendidos do `S-CON` diferente do calculado pelo aplicativo.

Na comparação final, usamos um total de 50 perguntas simuladas em cinco idiomas e fizemos cada pergunta 3 vezes por configuração. Das 150 respostas de cada configuração, 82 atenderam aos critérios da avaliação automática antes das mudanças e 139 depois.

O número total de respostas com erros graves caiu de 10 para 8. Na interpretação, caiu de 9 para 2, mas na codificação subiu de 1 para 6. Mesmo após as mudanças, algumas respostas ainda aceitavam códigos incompatíveis ou indicavam um número incorreto de pranchas em que aparecia determinado código.

Nas mesmas condições, o GPT-6.1 Terra e o GPT-6.3 Astra atenderam aos critérios em todas as 150 respostas de cada modelo. Nenhum dos dois está disponível nesta versão.

A comparação se concentrou em erros específicos. Incluímos perguntas semelhantes às que usamos durante a revisão dos assistentes. Usamos alguns modelos tanto para gerar as respostas quanto para avaliá-las. A exatidão das respostas não foi verificada por especialistas em psicologia clínica. Cabe ao examinador conferir os códigos e as explicações com base no material original e tomar a decisão final.

[Registro do modelo e da avaliação](../../benchmarks/2026-12-24/evidence.md) · [Histórico completo de versões](../../../CHANGELOG.pt-BR.md)
