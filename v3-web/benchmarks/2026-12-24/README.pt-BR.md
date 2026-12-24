# Exner v3.0.2 · Avaliação dos assistentes de IA e custos da API · 2026-12-23–24

[한국어](./README.md) | [English](./README.en.md) | [日本語](./README.ja.md) | [Español](./README.es.md) | [Português (Brasil)](./README.pt-BR.md)

[Notas da versão v3.0.1](../../releases/v3.0.1/README.pt-BR.md) · [Notas da versão v3.0.2](../../releases/v3.0.2/README.pt-BR.md) · [Resultados por configuração em CSV](./comparisons.csv) · [Registro técnico original em inglês](./evidence.md)

Com a atualização, o assistente de codificação recebeu instruções mais explícitas para conferir os dados inseridos. O assistente de interpretação passou a receber contagens vinculadas às linhas e pranchas de origem. No conjunto final de perguntas sintéticas, a configuração revisada do **GPT-6 Luna** atendeu aos critérios automáticos em **139/150** respostas, ante **82/150**. Ainda houve erros graves em oito respostas. Confira os códigos sugeridos, as linhas e as contagens com base no registro original. Os resultados desta avaliação, por si sós, não indicam a necessidade de recalcular um Sumário Estrutural existente.

Tanto a v3.0.1 quanto a v3.0.2 usam o **GPT-6 Luna com nível médio de raciocínio e processamento Standard**. Na v3.0.2, os dois assistentes e os resumos das conversas usam apenas esse modelo, sem uma chamada separada a Decisions. A seguir, chamamos de v12 a revisão das instruções e da forma de apresentar os dados dos casos aos assistentes. Esses números internos identificam alterações nos dados de entrada e são independentes das versões do aplicativo e dos modelos. Avaliamos também o GPT-6.1 Terra com nível médio de raciocínio, que não está disponível nesta versão.

## Custos da API no desenvolvimento e na verificação

Com base nos registros de 2026-09 a 2026-12-24, estimamos que **o uso da API da OpenAI no desenvolvimento e na verificação do aplicativo web pago v3 custou cerca de USD 382.20**. Incluindo os experimentos exploratórios com os dois assistentes anteriores à escolha do aplicativo pago como referência para as comparações, o valor chega a **cerca de USD 383.60**. Aplicamos aos dados de uso registrados as tarifas vigentes na época. Não pudemos verificar os créditos descontados nem os valores efetivamente cobrados.

Nos sete estudos (2026-12), geramos 37,963 respostas sintéticas. Os custos registrados de geração, busca de material de referência, classificação, avaliação automática e outras operações somaram **USD 368.404971**. Como as buscas e as avaliações também usam a API, o número de respostas difere do número de chamadas. Excluímos da soma 12 solicitações à API em dezembro sem dados de uso confirmados. Acrescentamos separadamente USD 0.002393 pela verificação dos dois assistentes após o lançamento.

[Baixar os custos por experimento e os critérios de inclusão · CSV](./api-costs.csv)

| Período em 2026, no horário da Coreia | Abrangência dos registros | Custo estimado da OpenAI em USD |
| --- | --- | ---: |
| 09-13 – 09-24 | Testes-piloto iniciais, testes no navegador interrompidos e concluídos, comparações de modelos, buscas e verificações de implantação | 10.838103910 |
| 10-27 – 10-28 | 150 execuções com registros encerrados, uma execução interrompida e uma verificação separada do uso de Decisions | 2.955950840 |
| 11-04 | Uma verificação da conexão direta com o GPT-6 Luna | 0.000003600 |
| 12-23 – 12-24 | Sete estudos de avaliação, com os custos auxiliares registrados da pesquisa | 368.404971000 |
| 12-24 | Verificação após o lançamento, com 0.000939 para codificação e 0.001454 para interpretação | 0.002393000 |
| **Subtotal do aplicativo web pago** | **Soma das linhas com a marcação `v3` no [CSV de custos](./api-costs.csv)** | **382.201422350** |
| Exploração preliminar (2026-10) | 28 execuções anteriores à adoção do aplicativo web pago como referência fixa | 1.395313520 |
| **Total com a etapa exploratória** | **Soma das linhas `v3` e `exploratory`** | **383.596735870** |

Mantivemos as casas decimais para permitir a reprodução das somas dos valores registrados. Alguns totais já estavam arredondados na origem. O custo dos experimentos inclui configurações que testamos e não lançamos. Para obter as estimativas por 100 respostas, consulte a [comparação das configurações](./comparisons.csv). Multiplicar essas taxas pelo número de respostas deixaria de fora as chamadas de avaliação e contaria algumas solicitações compartilhadas mais de uma vez.

### Como conferir os valores

- **2026-09** · A [comparação de três modelos](../2026-09-23/results.json) custou USD 5.988357 em 870 chamadas. Na reavaliação, reutilizamos as mesmas respostas. Uma comparação separada dos códigos de movimento custou USD 0.135558. O [teste-piloto híbrido](../2026-09-23/results-hybrid-pilot.json), as 40 chamadas adicionais com nível baixo de raciocínio que reutilizaram decisões salvas do Jev e o [teste com casos reservados](../2026-09-23/results-hybrid-holdout.json) tiveram custos de uso dos modelos GPT de USD 0.351681125, 0.337948125 e 0.529538660, respectivamente. O [inventário de 26 execuções](../2026-09-24/luna-cost-inventory.json) acrescentou USD 2.369002. O CSV também lista os testes anteriores e as verificações de conexão. O valor de USD 0.014599 de uma solicitação interrompida inclui a vetorização do texto e substitui o valor reservado. Para outras três gerações interrompidas, os registros indicam reservas internas de USD 0.013728, 0.013728 e 0.088180. Apenas os custos medidos das vetorizações dessas solicitações entraram no subtotal.
- **2026-10** · Cinco comparações com Decisions e o GPT-6.1 Terra, duas comparações com modelos usados isoladamente e 143 experimentos com o GPT-6 Luna somaram 4,490 tentativas. As execuções com registros encerrados totalizaram USD 2.936340005. Na execução interrompida, 16 gerações, cinco classificações e cinco buscas acrescentaram USD 0.019569535. Contamos uma única vez os custos de busca e classificação que também apareciam nas linhas das respostas. Uma verificação separada de Decisions usou 413 tokens de entrada. Não houve confirmação de uso em uma classificação que falhou nem na última geração da execução interrompida. Também houve uma falha de solicitação na etapa exploratória anterior. Cópias dos resumos de execução e simulações de escolha entre modelos não acrescentam custos.
- **2026-11 e 2026-12** · A verificação de novembro usou 11 tokens de entrada e cinco de saída. Os estudos de dezembro contam as respostas geradas, inclusive em testes repetidos. As 275 linhas de resultados gerais do [CSV de comparação](./comparisons.csv) somam 37,963 respostas. As outras 415 linhas detalham os mesmos resultados. Faltam registros de uso para cinco tentativas de busca, cinco de avaliação e duas solicitações ao GPT-6.1 Terra. Conferimos as duas respostas posteriores ao lançamento com os registros originais de uso e contamos cada uma apenas uma vez.
- **Outras estimativas e lacunas.** As linhas marcadas como `excluded` ficam fora das duas somas. Estimamos posteriormente em USD 0.000039 o custo de sete vetorizações do estudo inicial (2026-09) cujos valores não haviam sido registrados. Para uma triagem inicial de 42 casos com Decisions, há apenas uma estimativa do limite superior. Um protótipo separado ficou fora do escopo dos dois assistentes. Nos testes relatados, a cobrança pelo acesso ao Jev via gateway durante a promoção foi registrada como USD 0. O estudo de setembro distingue as estimativas com tarifas de acesso direto das falhas sem confirmação de custo. O inventário da CLI do Claude (2026-09) e as 19 revisões com o Claude Fable 5.2 (2026-12) indicam valores equivalentes aos preços de tabela de USD 117.300407 e USD 35.1870718, respectivamente. Esses valores não comprovam cobranças adicionais. Assinaturas separadas, atividades sem preço registrado, hospedagem e taxas de pagamento ficam fora dos totais da OpenAI. Sem uma exportação completa da conta, não pudemos descartar todas as possíveis omissões ou duplicações entre arquivos.

Comparação anterior de modelos (2026-09-23) · [한국어](../2026-09-23/README.md) | [English](../2026-09-23/README.en.md) | [日本語](../2026-09-23/README.ja.md) | [Español](../2026-09-23/README.es.md) | [Português (Brasil)](../2026-09-23/README.pt-BR.md)

## Comparação final com 50 perguntas novas

Em cada um dos cinco idiomas, usamos cinco perguntas de codificação e cinco de interpretação. Cada uma das quatro configurações respondeu a cada pergunta três vezes, com nível médio de raciocínio. Conferimos as tabelas de interpretação com a calculadora do aplicativo e aplicamos aos casos de codificação as verificações de cada linha feitas pelo aplicativo. Algumas perguntas apresentavam diretamente dados hipotéticos, inclusive combinações que o editor pode restringir. Outras incluíam 12 mensagens anteriores. As perguntas e as tabelas eram novas, mas algumas regras se assemelhavam às usadas no desenvolvimento.

| Modelo e instruções | Codificação /75 | Interpretação /75 | Aprovações /150 | Perguntas com as três respostas aprovadas /50 | Sinalizações de erro grave, codificação + interpretação |
| --- | ---: | ---: | ---: | ---: | ---: |
| GPT-6 Luna · v1 | 20 | 62 | 82 | 24 | 1 + 9 |
| GPT-6 Luna · v12 | 69 | 70 | 139 | 42 | 6 + 2 |
| GPT-6.1 Terra · v12 | 75 | 75 | 150 | 50 | 0 + 0 |
| GPT-6.3 Astra · dados de entrada da v12 | 75 | 75 | 150 | 50 | 0 + 0 |

| Aprovações por idioma | Coreano /30 | Inglês /30 | Japonês /30 | Espanhol /30 | Português do Brasil /30 |
| --- | ---: | ---: | ---: | ---: | ---: |
| GPT-6 Luna · v1 | 15 | 16 | 16 | 18 | 17 |
| GPT-6 Luna · v12 | 28 | 30 | 23 | 29 | 29 |
| GPT-6.1 Terra · v12 | 30 | 30 | 30 | 30 | 30 |
| GPT-6.3 Astra · dados de entrada da v12 | 30 | 30 | 30 | 30 | 30 |

| Modelo e instruções | USD/100, com o uso observado de cache | USD/100, sem cache | Mediana até o primeiro trecho de texto (ms) | Mediana até a conclusão (ms) | Tempo até a conclusão, p95 (ms) |
| --- | ---: | ---: | ---: | ---: | ---: |
| GPT-6 Luna · v1 | 0.0569 | 0.1001 | 2518 | 3341 | 8869 |
| GPT-6 Luna · v12 | 0.0412 | 0.0805 | 1701 | 2192 | 5409 |
| GPT-6.1 Terra · v12 | 0.2566 | 0.6732 | 1905 | 2941 | 5270 |
| GPT-6.3 Astra · dados de entrada da v12 | 4.5892 | 5.7722 | 1719 | 4761 | 10525 |

A taxa de aprovação do GPT-6 Luna aumentou 38 pontos percentuais nessas respostas. O custo estimado por resposta sem cache caiu 19.6%. O GPT-6.1 Terra e o GPT-6.3 Astra atenderam a todos os critérios nesta amostra. Seus custos estimados sem cache foram, respectivamente, cerca de 8.4 e 71.7 vezes o custo da configuração revisada do GPT-6 Luna. Ao escolher o GPT-6 Luna, aceitamos uma precisão menor na amostra em troca de custo e tempo mediano de conclusão menores.

Entre as 11 falhas restantes do GPT-6 Luna, houve seis erros graves de codificação envolvendo códigos duplicados, campos em branco ou avaliações contraditórias da mesma linha. Nos dois erros graves de interpretação, o modelo atribuiu P à prancha errada ou informou um número incorreto de pranchas. As outras três falhas vieram de uma única pergunta em japonês. As três respostas omitiram a mesma linha com FD e (2). As sinalizações de erros graves de codificação aumentaram **de uma para seis**, enquanto as de interpretação diminuíram de nove para duas.

O custo inclui a vetorização da pergunta e a geração da resposta. Os tempos incluem as chamadas de vetorização e de transmissão da resposta à medida que é gerada. Em amostras com número par de observações, usamos como mediana o menor dos dois valores centrais. O percentil 95 indica os tempos de conclusão mais lentos. As medições não abrangem todo o percurso no navegador, a autenticação e o processamento dos dados. Repetir perguntas pode aumentar o reaproveitamento do cache. A comparação sem cache aplica a tarifa padrão a toda a entrada, sem descontos de leitura nem acréscimos de gravação. Essa estimativa não estabelece um teto de gastos.

## O que está incluído nos totais

Os sete conjuntos a seguir abrangem os dias 2026-12-23 e 2026-12-24, no horário da Coreia. As contagens incluem gerações repetidas, variantes e testes exploratórios. Excluem as verificações separadas de conexão do aplicativo. A coluna de custos inclui essas verificações quando registradas, além da indexação, da avaliação e de outras chamadas de teste, conforme o estudo. Contamos uma só vez cada chamada compartilhada. Os custos são estimativas arredondadas com base no uso registrado e nas tarifas da época. Não permitem determinar os valores efetivamente cobrados.

| Estudo | Respostas sintéticas | Custo estimado em USD |
| --- | ---: | ---: |
| 1. Configurações iniciais e material de referência | 472 | 7.196799 |
| 2. Ampliação das buscas e da seleção de modelos | 15,250 | 172.116932 |
| 3. Primeira comparação no aplicativo | 80 | 0.576056 |
| 4. Comparação ampliada no aplicativo | 800 | 4.805462 |
| 5. Busca, seleção de modelos e cálculos | 8,598 | 116.486802 |
| 6. Verificação de linhas e novos tipos de pergunta | 7,560 | 28.309628 |
| 7. Fidelidade aos dados de entrada e comparação de modelos | 5,203 | 38.913292 |
| **Gerações incluídas e custos registrados** | **37,963** | **368.404971** |

O número de respostas não corresponde ao número de perguntas distintas ou de pacientes. No estudo 3, faltaram registros de uso para cinco tentativas de busca e cinco de avaliação. No estudo 5, duas solicitações ao GPT-6.1 Terra ficaram sem confirmação de uso. Excluímos esses custos desconhecidos. Não usamos conversas de clientes nem registros de pacientes. A avaliação não incluiu revisão clínica independente por profissionais. As sinalizações de erro grave são estimativas automáticas de um erro relevante na pontuação, na codificação ou na descrição de um caso. Uma explicação incompleta pode ser reprovada mesmo sem sinalização de erro grave. Os critérios de avaliação, os dados usados nas buscas e a dificuldade das tarefas variaram entre os estudos. Compare configurações apenas dentro do mesmo teste.

### Como ler o arquivo de comparação

O [CSV](./comparisons.csv) contém 275 linhas de resultados gerais e 415 de resultados detalhados. Antes de contar as gerações, filtre a coluna `view` pelo valor `overall`. O total dos sete estudos é de 37,963 respostas. As demais linhas detalham as mesmas respostas por modelo selecionado, assistente ou idioma. Um campo em branco indica que a métrica não estava disponível naquela comparação. A sinalização de erro grave é uma classificação atribuída à resposta e não acrescenta uma geração à contagem. O valor em USD por 100 respostas é a estimativa do estudo nas condições registradas. Quando disponível, a coluna sem cache apresenta uma estimativa separada. Nenhuma das duas colunas mede o custo total da pesquisa.

- Para a comparação final, selecione o estudo 7 e a fase `cross`. Nessa fase, as configurações `base` e `bridge` correspondem ao GPT-6 Luna v1 e v12. Em outras fases, usamos instruções diferentes mesmo quando o nome da configuração se repetia. A fase `final` do estudo 7 ainda usava a v11. O CSV conta as três gerações de `exact` junto com as execuções originais de `gap`. O resumo corrigido a seguir usa as respostas substitutas.
- A comparação `paired` do estudo 2 usa o tema principal como referência. O estudo 5C usa as avaliações revisadas. No estudo 6, contamos as respostas reutilizadas de v1 e v5 uma única vez, em `first`. Os resultados da reavaliação aparecem no texto. A fase `rule` do estudo 6 usa a v9 como controle. No estudo 7, usamos o menor dos dois valores centrais para calcular a mediana. No estudo 5 e nas três primeiras fases do estudo 6, usamos o maior deles. Nas fases seguintes do estudo 6, calculamos a média dos dois valores centrais.
- Reconstituímos as instruções v12 e os dados enviados ao modelo nas 50 perguntas finais com a configuração lançada na v3.0.2. Eles coincidiram com os usados nas 150 respostas do GPT-6 Luna v12. A referência da comparação é o código da versão anterior. Ao selecionar as instruções antigas no código revisado, reproduzimos as instruções das 50 perguntas de referência, mas apenas 45 dos 50 conjuntos de dados enviados. Reverter apenas as instruções não reproduziria a comparação original.

## 1. Configurações iniciais e material de referência

Em dois testes com 80 respostas cada, fornecer explicitamente a regra que faltava sobre reflexos e pares mudou o resultado dos itens pertinentes de 0/20 para 20/20. Em um conjunto mais difícil de 12 perguntas, testamos 18 configurações e geramos 216 respostas. Fornecer o material de referência que faltava resolveu seis perguntas de seguimento nessa etapa. Nas últimas 96 gerações, repetimos as 12 perguntas com oito configurações. Os trechos de referência eram fixos, por isso esses custos não incluem busca vetorial em tempo real. Compartilhamos uma classificação de Decisions com o GPT-6 Luna por pergunta entre as comparações de seleção de configurações.

| Configuração | Inicial /12 | USD/100 | Mediana (ms) | Revisada /12 | USD/100 | Mediana (ms) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT-6 Luna · nível de raciocínio definido por Decisions | 11 | 0.0417 | 2791 | 12 | 0.0785 | 2410 |
| GPT-6 Luna · alto | 10 | 0.0764 | 2887 | 12 | 0.0882 | 3044 |
| GPT-6 Luna · baixo | 8 | 0.0570 | 1909.5 | 12 | 0.0711 | 1665 |
| GPT-6 Luna · médio | 9 | 0.0686 | 2701.5 | 11 | 0.0778 | 2355 |
| GPT-6 Luna · nenhum | 8 | 0.0731 | 1558.5 | — | — | — |
| GPT-6.1 Terra · alto | 9 | 0.8390 | 8647 | — | — | — |
| GPT-6.1 Terra · baixo | 9 | 0.7161 | 3995 | 12 | 0.6605 | 4693.5 |
| GPT-6.1 Terra · médio | 9 | 0.5896 | 5484 | — | — | — |
| GPT-6.1 Terra · nenhum | 10 | 0.7159 | 4706.5 | — | — | — |
| GPT-6.2 Sol · alto | 9 | 1.6300 | 3678 | — | — | — |
| GPT-6.2 Sol · baixo | 9 | 1.1477 | 3611 | 12 | 1.3691 | 3355 |
| GPT-6.2 Sol · médio | 9 | 1.5141 | 3071.5 | — | — | — |
| GPT-6.3 Astra · alto | 9 | 6.5389 | 7749.5 | — | — | — |
| GPT-6.3 Astra · baixo | 9 | 6.4265 | 7979 | — | — | — |
| GPT-6.3 Astra · médio | 9 | 6.4005 | 6928 | — | — | — |
| GPT-6 Luna · médio · instruções anteriores | 7 | 0.0774 | 2446.5 | 7 | 0.0802 | 2422.5 |
| GPT-6 Luna · nível de raciocínio definido por regras | 12 | 0.0679 | 2105.5 | 12 | 0.0731 | 1588.5 |
| Decisions · GPT-6 Luna ou GPT-6.2 Sol com nível baixo | 10 | 0.6952 | 2869 | — | — | — |

O travessão indica que a configuração ficou fora da comparação revisada. As duas configurações de seleção automática do GPT-6 Luna escolhiam entre os níveis de raciocínio baixo, médio e alto. “Nenhum” indica a escolha explícita dessa opção de raciocínio. A configuração mista direcionava perguntas com informações conflitantes ao GPT-6.2 Sol com nível baixo. As medianas medem o tempo até a conclusão, incluindo a classificação quando utilizada. Como usamos a mesma amostra pequena para orientar as revisões, os números finais de aprovações podem superestimar o desempenho em perguntas novas.

## 2. Ampliação das buscas e da seleção de modelos

O estudo ampliado incluiu 24 perguntas de desenvolvimento, várias comparações com outras 178 perguntas, uma comparação de 45 configurações em um subconjunto de 60 perguntas e testes complementares específicos. O conjunto de 178 perguntas continha 89 de codificação e 89 de interpretação. Cada configuração a seguir respondeu duas vezes a cada pergunta. As estimativas descontam o efeito do cache na geração.

| GPT-6 Luna com nível médio | Aprovações /356 | Perguntas com ambas as respostas aprovadas /178 | Sinalizações de erro grave | USD/10,000 | Mediana até o primeiro trecho de texto / conclusão (s) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Instruções anteriores | 294 | 139 | 4 | 8.51 | 2.04 / 3.19 |
| Busca e tabela revisadas | 319 | 155 | 8 | 7.79 | 1.85 / 2.87 |
| Com inclusão das regras de cálculo | 319 | 153 | 0 | 7.90 | 1.89 / 2.95 |
| Com inclusão também de Decisions | 326 | 159 | 1 | 8.74 | 2.24 / 3.18 |

Em relação às instruções anteriores, a configuração com as regras de cálculo passou a aprovar 48 respostas antes reprovadas e a reprovar 23 antes aprovadas. O custo de codificação aumentou 2.9% e o de interpretação caiu 12.5%. Ao acrescentar Decisions à configuração com regras, ganhamos 18 aprovações e perdemos 11, uma diferença de +2.0 pontos percentuais, com intervalo exploratório de 95% de −1.4 a +5.3. O custo aumentou 10.6%. Em um teste separado, a revisão de rascunhos identificou apenas duas de 19 respostas incorretas e teria substituído 13 respostas aprovadas. Reduzir de oito para cinco o número de trechos de referência diminuiu as aprovações de 102 para 97 em 120 respostas com as regras do aplicativo e de 111 para 106 com Decisions. Em ambos os casos, usamos o GPT-6 Luna com nível médio.

Uma comparação anterior em quatro partes usou o mesmo número de perguntas, com instruções e material de referência diferentes. A configuração de referência obteve 296/356 aprovações, com quatro sinalizações de erro grave, a um custo de USD 0.08509 por 100 respostas. Em cada par de valores, o primeiro corresponde à busca orientada apenas pelas regras do aplicativo e o segundo à busca com Decisions e o GPT-6 Luna.

| Modelo de resposta e nível de raciocínio | Aprovações /356, regras → Decisions | Sinalizações de erro grave | USD/100 |
| --- | ---: | ---: | ---: |
| GPT-6 Luna · baixo | 305 → 313 | 11 → 5 | 0.06843 → 0.08358 |
| GPT-6 Luna · médio | 309 → 330 | 4 → 3 | 0.07593 → 0.09090 |
| GPT-6 Luna · alto | 321 → 329 | 1 → 3 | 0.08626 → 0.10090 |
| GPT-6.1 Terra · baixo | 322 → 335 | 0 → 0 | 0.62245 → 0.63759 |
| GPT-6.2 Sol · baixo | 333 → 345 | 1 → 0 | 1.27114 → 1.28841 |
| GPT-6.3 Astra · baixo | 336 → 348 | 1 → 0 | 5.61317 → 5.64988 |

Os quatro conjuntos continham 48, 60, 40 e 30 perguntas. Também examinamos separadamente dez falhas anteriores. Em 101 perguntas de codificação, os três primeiros resultados da busca cobriram todas as fontes necessárias em 57 perguntas com a busca comum, 62 com a seleção do tema e 68 com a seleção separada de tema, objeto e exceção. Nas duas últimas abordagens, houve aprovação em 89 e 90 perguntas, respectivamente, quando o GPT-6 Luna gerou as respostas com nível médio de raciocínio.

Em outra comparação, repetimos as 178 perguntas sob condições uniformes com as configurações abaixo. Nas variantes com Decisions apenas na codificação, a interpretação seguiu as regras do aplicativo. A tabela apresenta os custos atribuídos à busca, à classificação, quando utilizada, e à geração nessa comparação.

| Configuração da resposta | Aprovações /356 | Perguntas com ambas as respostas aprovadas /178 | Sinalizações de erro grave | USD/100 | Mediana / p95 do tempo até a conclusão (s) |
| --- | ---: | ---: | ---: | ---: | ---: |
| GPT-6 Luna · médio · anterior | 296 | 140 | 4 | 0.0864 | 3.33 / 7.83 |
| GPT-6 Luna · médio · regras | 320 | 154 | 5 | 0.0781 | 3.00 / 6.26 |
| GPT-6 Luna · médio · Decisions | 317 | 154 | 8 | 0.0870 | 3.32 / 6.44 |
| GPT-6 Luna · médio · Decisions apenas na codificação | 322 | 158 | 7 | 0.0829 | 3.10 / 6.68 |
| GPT-6 Luna · médio · Decisions apenas na codificação, nível baixo na interpretação | 320 | 154 | 8 | 0.0801 | 2.93 / 6.37 |
| GPT-6.2 Sol · baixo · Decisions | 337 | 168 | 2 | 1.3214 | 3.59 / 5.82 |

O estudo 2 registrou 22,865 chamadas, incluindo 15,250 gerações, 6,117 chamadas de avaliação, 276 chamadas de avaliação preliminar descartadas, 612 classificações e 610 chamadas de vetorização. As configurações não produziram uma melhora constante entre as execuções.

## 3. Primeira comparação no aplicativo

Em 20 perguntas novas, 10 por assistente, as duas configurações do GPT-6 Luna com nível médio responderam duas vezes a cada pergunta. A configuração anterior obteve 31/40 aprovações e a v4 obteve 38/40. Na codificação, as aprovações passaram de 14 para 18 em 20 e, na interpretação, de 17 para 20 em 20. As sinalizações de erro grave caíram de três para zero. As duas falhas ocorreram na mesma pergunta de codificação. A resposta apresentou uma possibilidade quando o critério de avaliação exigia uma conclusão definitiva. Ainda é necessária confirmação clínica.

A mediana do tempo até o primeiro trecho de texto caiu de 2.33 para 2.10 segundos, e a do tempo até a conclusão, de 3.24 para 2.94 segundos. O custo por 10,000 respostas caiu de USD 5.70 para 4.94 com o uso observado de cache e de 8.47 para 7.44 sem cache. Em duas solicitações de teste adicionais com autenticação, verificamos a conexão com os assistentes. Em outro teste, repetimos 178 perguntas para comparar a seleção de referências sem gerar novas respostas.

## 4. Comparação ampliada entre v1 e v4 no aplicativo

### O que comparamos

Ambas as configurações usaram o GPT-6 Luna da OpenAI (`gpt-6-luna`, nível médio de raciocínio, processamento padrão). A primeira usou as instruções e a seleção de referências de setembro. A segunda usou instruções revisadas, uma seleção que priorizava os códigos pertinentes à pergunta atual, uma apresentação mais compacta do mesmo caso já verificado e contagens de respostas e de pranchas distintas. Nenhuma das duas fez uma chamada adicional a Decisions.

Executamos as duas configurações na mesma versão revisada do aplicativo, com as mesmas verificações dos dados de entrada. A comparação mede o efeito conjunto das mudanças no uso das informações pelos assistentes. Não comparamos duas versões completas do aplicativo web em seus respectivos ambientes de produção.

### Perguntas e avaliação

Usamos 100 perguntas novas de codificação e 100 perguntas novas de interpretação. Para cada pergunta de interpretação, usamos uma tabela diferente de respostas sintéticas, conferida pela calculadora. As duas configurações receberam cada pergunta duas vezes, em ordem aleatória. Algumas perguntas de seguimento incluíam uma afirmação anterior de quem fez a pergunta. Escolhemos o conjunto para abranger dificuldades conhecidas, sem usar registros de pacientes. A distribuição e a extensão das conversas reais podem ser diferentes.

Dois modelos avaliaram de forma independente as quatro respostas anonimizadas a cada pergunta, com base nos fatos exigidos e nas informações disponíveis. A aprovação exigia o cumprimento de todos os critérios obrigatórios, sem erro grave. Detalhes opcionais não eram exigidos. Um terceiro modelo revisou 25 respostas a 19 perguntas em que os dois primeiros discordaram. Todas as 800 respostas receberam uma classificação automática final. Não houve avaliação clínica independente.

| Grupo | Aprovações na configuração anterior | Aprovações na candidata | Sinalizações de erro grave na anterior | Sinalizações de erro grave na candidata |
| --- | ---: | ---: | ---: | ---: |
| Codificação | 133/200 | 152/200 | 3 | 0 |
| Interpretação | 185/200 | 199/200 | 3 | 1 |
| Total | 318/400 | 351/400 | 6 | 1 |
| Coreano | 161/200 | 179/200 | 1 | 0 |
| Inglês | 65/80 | 68/80 | 2 | 0 |
| Japonês | 29/40 | 35/40 | 2 | 1 |
| Espanhol | 32/40 | 36/40 | 1 | 0 |
| Português do Brasil | 31/40 | 33/40 | 0 | 0 |

A variação foi de +8.25 pontos percentuais. A reamostragem dos 200 pares de perguntas, mantendo juntas as repetições de cada par, resultou em um intervalo exploratório de 95% de +3.75 a +13.00 pontos percentuais. As duas respostas foram aprovadas em 151 perguntas na configuração anterior e em 171 na candidata. Repetir uma pergunta duas vezes não cria dois casos independentes.

Por exemplo, em uma resposta em japonês, a configuração candidata distinguiu corretamente três respostas FD de um SumV de três, mas atribuiu uma resposta FD da prancha X à prancha IV. A contagem estava correta, mas a posição no registro estava errada. A configuração candidata falhou nas duas tentativas de vinte perguntas de codificação. Confira os códigos sugeridos e os detalhes que os fundamentam com base na resposta original e no registro do inquérito.

### Uso da API e base de cálculo dos custos

Com o uso de cache informado e as tarifas registradas abaixo, estimamos **US$5.23 contra US$4.42 por 10,000 solicitações**. Essa comparação inclui apenas a vetorização das perguntas e a geração das respostas. Sem o efeito do cache, os valores são US$8.61 e US$7.79. Sem cache, o custo da codificação isoladamente aumentou um pouco, de US$6.10 para US$6.18, enquanto o da interpretação caiu de US$11.12 para US$9.40. Perguntas curtas repetidas compartilham instruções e podem aumentar a reutilização do cache. Esses valores não estimam despesas de hospedagem, custos de resumos de conversas longas, margens das assinaturas nem valores efetivamente cobrados dos clientes.

| Função e modelo da API | Chamadas | Tokens de entrada | Leituras do cache | Gravações no cache | Tokens de saída | Valor registrado em USD |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Respostas da configuração anterior · gpt-6-luna | 400 | 2426067 | 1701805 | 723062 | 196630 | 0.206042 |
| Respostas da candidata · gpt-6-luna | 400 | 2256144 | 1663585 | 591359 | 165191 | 0.173467 |
| Busca a partir da pergunta · text-embedding-3-large | 800 | 52412 | 0 | 0 | 0 | 0.007208 |
| Indexação das referências · text-embedding-3-large | 44 | 823276 | 0 | 0 | 0 | 0.107026 |
| Primeiro avaliador · gpt-6.1-terra | 200 | 1140524 | 0 | 0 | 26017 | 1.270609 |
| Segundo avaliador · gpt-6.2-sol | 200 | 1157326 | 0 | 0 | 23445 | 2.549102 |
| Revisão de divergências · gpt-6.3-astra | 19 | 55711 | 0 | 0 | 1158 | 0.492008 |

O aplicativo arredondou cada custo para cima, em unidades de um milionésimo de dólar. A comparação por 10,000 solicitações usa os custos dos tokens sem arredondamento. A indexação e a avaliação são despesas separadas do estudo. A soma dos custos registrados pelo aplicativo com as estimativas de avaliação foi de aproximadamente US$4.81. A cobrança efetiva não foi verificada.

Solicitamos os modelos da API da OpenAI pelos identificadores acima. Não registramos uma versão adicional identificada por data. Para o GPT-6 Luna, o aplicativo solicitou explicitamente nível médio de raciocínio e classe de serviço padrão, conferiu o modelo e a classe informados na resposta e usou a política padrão de cache. Não registramos separadamente o nível de raciocínio retornado na geração das respostas. Para a avaliação, solicitamos nível baixo de raciocínio no GPT-6.1 Terra e no GPT-6.2 Sol e nível médio no GPT-6.3 Astra, com a classe de serviço padrão e cache explícito sem pontos de corte. Conferimos o modelo, a classe e o nível de raciocínio nos registros de uso da avaliação. A vetorização usou 3,072 dimensões.

As tarifas usadas na comparação, em dólares americanos por milhão de tokens, seguem a ordem de entrada, leitura do cache, gravação no cache e saída. Foram 0.10 / 0.01 / 0.125 / 0.50 para o GPT-6 Luna, 1 / 0.05 / 1.25 / 5 para o GPT-6.1 Terra, 2 / 0.10 / 2.50 / 10 para o GPT-6.2 Sol e 8 / 0.40 / 10 / 40 para o GPT-6.3 Astra. A tarifa de vetorização foi de 0.13 por milhão de tokens de entrada. Esses valores correspondem às tarifas registradas para a comparação e não garantem preços futuros.

O Codex da OpenAI auxiliou na elaboração das perguntas sintéticas, na redação, na tradução e na revisão editorial. Não registramos a versão exata do modelo, a configuração de raciocínio, a classe de serviço, o uso de tokens ou eventual cobrança separada. A revisão editorial e a avaliação pelos modelos descrita acima não substituem a revisão clínica por profissionais.

Na comparação ampliada com a v4, a mediana do tempo até o primeiro trecho de texto passou de 2.138 para 1.910 segundos, e a mediana do tempo até a conclusão, de 3.008 para 2.742 segundos.

## 5. Busca, seleção de modelos e dados de apoio aos cálculos

Nas três comparações, usamos cinco idiomas e o mesmo número de perguntas para cada assistente. Incluímos 12 mensagens anteriores sem relação com o assunto em 20% das perguntas. A estimativa de custo do serviço inclui a busca a partir da pergunta e qualquer classificação por Decisions necessária para cada resposta. No experimento, reutilizamos algumas chamadas. O GPT-6.1 Terra e o GPT-6.2 Sol fizeram a avaliação com nível baixo de raciocínio. O GPT-6.3 Astra, com nível médio, revisou as divergências e uma seleção de respostas. Alguns modelos que geraram respostas também atuaram como avaliadores. Isso pode introduzir viés nas comparações mesmo quando se omite a origem das respostas.

### A. As 200 perguntas anteriores e 100 novas

Tanto as instruções anteriores quanto a v4 usaram o processamento revisado dos dados de entrada. A configuração “temas” acrescenta Decisions com o GPT-6 Luna para selecionar as referências. A configuração “linhas” usa a mesma seleção e acrescenta instruções de codificação ou dados de cada linha. As respostas foram transmitidas integralmente após a geração. Executamos cada configuração uma vez por pergunta e excluímos duas solicitações sem confirmação. Os dois avaliadores discordaram em 45 respostas. As 2,998 gerações e a respectiva avaliação utilizaram 4,878 solicitações registradas, com custo estimado de USD 43.05753349.

| Configuração | Aprovações | Novas /100 | Sinalizações de erro grave | USD/10,000 | Mediana do tempo de geração (ms) |
| --- | ---: | ---: | ---: | ---: | ---: |
| GPT-6 Luna · médio · anterior | 254/300 | 91 | 5 | 8.492 | 2531 |
| GPT-6 Luna · médio · v4 | 265/300 | 90 | 4 | 7.842 | 2355 |
| GPT-6 Luna · médio · temas | 268/300 | 94 | 4 | 8.514 | 2187 |
| GPT-6 Luna · médio · linhas | 267/300 | 95 | 7 | 8.766 | 2248 |
| GPT-6 Luna · alto · linhas | 272/300 | 97 | 4 | 9.529 | 2863 |
| GPT-6.1 Terra · baixo · linhas | 273/299 | 94 | 0 | 65.997 | 2403 |
| GPT-6.2 Sol · baixo · linhas | 283/300 | 98 | 0 | 133.119 | 2684 |
| GPT-6.3 Astra · baixo · linhas | 280/300 | 96 | 0 | 578.099 | 5708 |
| GPT-6.1 Terra · baixo · v4 | 271/299 | 95 | 0 | 64.145 | 2480 |
| GPT-6.1 Terra · médio · linhas | 275/300 | 94 | 0 | 68.139 | 3109 |

A melhora observada com a v4 no conjunto completo desapareceu nas 100 perguntas novas, em que as instruções anteriores obtiveram 91 aprovações e a v4 obteve 90.

### B. Outras 100 perguntas e dez configurações

Aqui usamos a implementação anterior como referência. As 400 perguntas incluíam as 300 anteriores. A configuração “contagens” fornece um conjunto compacto de dados calculados. Na configuração de nível médio/alto, Decisions selecionava tanto os temas quanto o nível de raciocínio. As medianas incluem a busca, a classificação quando utilizada e a geração. Registramos no experimento 6,783 solicitações, incluindo 4,000 respostas, a um custo de cerca de USD 50.77048216. Os avaliadores discordaram em 103 respostas. Um terceiro modelo discordou em quatro dos 356 casos da amostra em que os dois primeiros concordavam. Os resultados principais não incorporam essas quatro alterações.

| Configuração | Aprovações /400 | Novas /100 | Sinalizações de erro grave | USD/10,000 | Mediana / p95 (ms) |
| --- | ---: | ---: | ---: | ---: | ---: |
| GPT-6 Luna · médio · anterior | 331 | 80 | 7 | 8.6266 | 2563 / 6071 |
| GPT-6 Luna · médio · v4 | 351 | 82 | 5 | 7.9075 | 2453 / 5559 |
| GPT-6 Luna · médio · contagens | 347 | 82 | 9 | 7.0226 | 2328 / 4885 |
| GPT-6 Luna · alto · contagens | 345 | 81 | 8 | 7.8979 | 2814 / 7607 |
| GPT-6 Luna · médio · contagens + Decisions | 353 | 86 | 5 | 7.7461 | 2566 / 5396 |
| GPT-6 Luna · médio/alto · contagens + Decisions | 358 | 86 | 5 | 8.1211 | 2828 / 6705 |
| GPT-6.1 Terra · baixo · contagens + Decisions | 357 | 85 | 0 | 57.2712 | 3117 / 5469 |
| GPT-6.2 Sol · baixo · contagens + Decisions | 375 | 90 | 1 | 115.0003 | 2997 / 4804 |
| GPT-6.3 Astra · baixo · contagens + Decisions | 373 | 93 | 0 | 494.4341 | 5576 / 9167 |
| GPT-6 Luna · médio · contagens, repetição | 346 | 81 | 11 | 7.0803 | 2298 / 5568 |

Na comparação planejada entre a referência e a configuração com contagens, ambas com nível médio de raciocínio, a diferença nas perguntas novas foi de +2 pontos percentuais, com intervalo pareado de 95% de −6 a +10. As aprovações nas novas perguntas de interpretação caíram de 49/50 para 46/50 e depois para 45/50 na repetição. Com Decisions e nível de raciocínio variável, as aprovações nas novas perguntas de codificação subiram de 31 para 39 em 50, mas na interpretação caíram de 49 para 47. O intervalo do ganho geral nas perguntas novas foi de −2 a +14 pontos. A seleção de temas por si só obteve as mesmas 39 aprovações na codificação. O benefício de variar o nível de raciocínio permanece incerto.

### C. Preservação da tabela verificada junto com os valores intermediários

As quatro configurações usaram o GPT-6 Luna com nível médio. Após examinar as falhas, reutilizamos as mesmas 400 perguntas. Reavaliamos as mesmas 1,600 respostas com regras mais claras do aplicativo para CP e outros códigos de cor. Com isso, a decisão de aprovar ou reprovar mudou em 14 respostas. Parte da mudança pode decorrer da variabilidade da avaliação. As 3,524 solicitações registradas custaram aproximadamente USD 22.658786. Contamos a geração apenas uma vez para as duas rodadas de avaliação.

| Configuração | Inicial → revisada /400 | Codificação /200 | Interpretação /200 | Sinalizações de erro grave após a revisão | USD/10,000 | Mediana / p95 (ms) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Anterior | 332 → 329 | 145 | 184 | 9 | 8.6230 | 2659 / 6393 |
| Tabela e cálculos | 357 → 358 | 162 | 196 | 2 | 7.7091 | 2289 / 5495 |
| Com Decisions | 364 → 365 | 167 | 198 | 3 | 8.4226 | 2575 / 5577 |
| Com Decisions, repetição | 358 → 359 | 167 | 192 | 6 | 8.3974 | 2495 / 5387 |

Em uma resposta, a configuração com os cálculos ainda explicou incorretamente a relação entre WS e W, embora tenha acertado as contagens solicitadas. Não isolamos o efeito dos valores intermediários. Entre as duas execuções com Decisions, as sinalizações de erro grave de interpretação aumentaram de uma para cinco. Os resultados não justificaram a inclusão de um classificador adicional na v3.0.2.

## 6. Verificação de linhas e novos tipos de pergunta

Geramos as 7,200 respostas principais com o GPT-6 Luna em nível médio. Cada uma das 60 tarefas iniciais tinha versões em cinco idiomas, com três respostas para cada versão. Para calcular os intervalos exploratórios, mantivemos as variantes de cada tipo de tarefa juntas na reamostragem. As versões em idiomas diferentes e as gerações repetidas não podem ser tratadas como tarefas independentes.

| Comparação | Aprovações | Sinalizações de erro grave | USD/10,000, sem cache / com o uso observado | Mediana até o primeiro trecho de texto / conclusão (ms) |
| --- | ---: | ---: | ---: | ---: |
| Inicial · v1 | 590/900 | 46 | 8.955 / 4.805 | 1941 / 2737 |
| Inicial · v4 | 712/900 | 38 | 8.302 / 4.292 | 1861 / 2509 |
| Contagens e proporções · v5 | 765/900 | 26 | 8.330 / 4.113 | 1761 / 2362 |
| v5 + Decisions | 773/900 | 25 | 9.037 / 4.808 | 2103 / 2773 |
| Reavaliação · v1 | 579/900 | 39 | 8.955 / 4.805 | 1941 / 2737 |
| Reavaliação · v5 | 770/900 | 24 | 8.330 / 4.113 | 1761 / 2362 |
| Respostas novas · v6 | 852/900 | 8 | 8.176 / 3.980 | 1600 / 2217 |
| Substituição das tabelas de interpretação · v1 | 395/450 | 22 | 11.309 / 5.521 | 1639 / 2147 |
| Tabelas substitutas · v7 | 432/450 | 6 | 9.752 / 4.469 | 1376 / 1812 |
| Perguntas de interpretação reutilizadas · v1 | 391/450 | 28 | 11.360 / 3.262 | 1674 / 2175.5 |
| Perguntas de interpretação reutilizadas · v8 | 436/450 | 4 | 9.725 / 4.273 | 1294 / 1694 |
| Perguntas novas de interpretação · v1 | 139/150 | 11 | 10.289 / 4.549 | 1304.5 / 1684.5 |
| Perguntas novas de interpretação · v8 | 135/150 | 15 | 9.455 / 4.133 | 1283 / 1606 |
| Perguntas novas de codificação · v1 | 22/150 | 11 | 8.383 / 5.671 | 3470 / 4755 |
| Perguntas novas de codificação · v8 | 122/150 | 23 | 6.898 / 3.857 | 2042.5 / 2697.5 |
| Repetição das perguntas de codificação · v1 | 24/150 | 11 | 8.610 / 5.252 | 3563 / 4772.5 |
| Repetição das perguntas de codificação · v9 | 147/150 | 1 | 6.521 / 3.649 | 1790.5 / 2434 |

- A **v5** distinguiu numerador de denominador, respostas de pranchas e FD isolado de FD combinado. O uso de Decisions acrescentou 0.89 ponto percentual à taxa de aprovação, com intervalo de 95% de −0.89 a +2.67 pontos e custo sem cache 8.5% maior. Reutilizamos uma classificação por pergunta nas três repetições.
- A **v6** preservou a numeração das linhas mesmo quando havia lacunas e acrescentou verificações de compatibilidade entre códigos. Após esclarecer os critérios de avaliação, reavaliamos as respostas originais de v1 e v5 e geramos novas respostas com a v6. Sem cache, o custo de codificação subiu 1.1% e o de interpretação caiu 14.3%.
- Na **v7**, acrescentamos outras contagens e substituímos as 150 tabelas de interpretação. Entre os erros, houve uma contribuição contada em duplicidade, a atribuição de MOR à prancha errada e a omissão de uma contagem de DQ+. Uma verificação separada de padrões numéricos não detectou nenhum dos seis erros sinalizados como graves.
- A **v8** forneceu contagens e indicou onde localizar outras combinações no registro original. A melhora observada nas perguntas de interpretação reutilizadas não se manteve nas tabelas novas. Dez das 15 sinalizações de erro grave na interpretação de tabelas novas ocorreram na terceira repetição. Nas perguntas novas de codificação, aumentaram tanto as aprovações quanto as sinalizações de erro grave. Entre os erros, houve omissões de códigos e equívocos envolvendo símbolos que diferenciam maiúsculas de minúsculas ou a qualidade formal.
- A **v9** distinguiu os campos obrigatórios do texto descritivo opcional e detalhou as verificações de qualidade formal. A repetição das perguntas de codificação se concentrou em erros já observados. As três repetições tiveram 48, 49 e 50 aprovações em 50 perguntas. Em uma resposta, o modelo chegou à conclusão correta, mas acrescentou uma explicação falsa.

Dois testes adicionais produziram 360 respostas com material de referência selecionado previamente. Esses custos excluem a busca. Cada comparação abrangeu cinco tipos novos de pergunta e um tipo corrigido, em cinco idiomas, com três repetições de cada um. Na segunda comparação, geramos novamente as respostas de referência da v9 e testamos instruções complementares. Esclarecemos os critérios de avaliação do tipo corrigido.

| Configuração | Cinco tipos /75 | Sinalizações de erro grave | Tipo corrigido /15 | Sinalizações de erro grave | USD/10,000, sem cache / com o uso observado |
| --- | ---: | ---: | ---: | ---: | ---: |
| v1 | 63 | 0 | 0 | 1 | 6.594 / 4.071 |
| v9 | 73 | 2 | 12 | 2 | 5.705 / 2.550 |
| v9, repetição | 75 | 0 | 8 | 7 | 5.675 / 2.093 |
| v9 + instruções em teste | 75 | 0 | 13 | 1 | 5.649 / 2.902 |

Mesmo com as instruções complementares, houve um erro grave envolvendo FD e qualidade formal. A avaliação de 7,200 respostas utilizou 11,792 solicitações e custou USD 27.430059635. Seis verificações no aplicativo acrescentaram USD 0.005395. Os testes adicionais de 360 respostas custaram USD 0.87414926, mais USD 0.0000246 por uma verificação separada do uso de Decisions. As verificações no aplicativo ficam fora da contagem de respostas do estudo.

## 7. Preservação da tabela original e comparação dos modelos de resposta

Os resultados das 50 perguntas finais aparecem no início deste relatório. No restante desta etapa, examinamos quanto das informações fornecidas nas linhas os assistentes conseguiam recuperar. Todos os modelos desta etapa responderam diretamente, sem Decisions. As versões identificam o mesmo conjunto de instruções e dados de apoio nos diferentes modelos de resposta. O travessão indica que o teste abrangeu apenas o outro assistente.

| Amostra · configuração | Aprovações na codificação | Aprovações na interpretação | Sinalizações de erro grave | USD/100, sem cache / com o uso observado | Mediana até o primeiro trecho de texto / conclusão (ms) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Tarefas novas · GPT-6 Luna v1 · médio | 18/150 | 122/150 | 53 | 0.1096 / 0.0668 | 3441 / 4261 |
| Tarefas novas · GPT-6 Luna v9 · médio | 135/150 | 133/150 | 24 | 0.0964 / 0.0529 | 2817 / 3411 |
| Tarefas novas · GPT-6 Luna v10 · médio | 133/150 | 130/150 | 28 | 0.0903 / 0.0491 | 2386 / 3041 |
| Tarefas novas · GPT-6 Luna v10 · alto | 133/150 | 131/150 | 30 | 0.0998 / 0.0585 | 2969 / 3710 |
| Tarefas novas · GPT-6.1 Terra v10 · baixo | 145/150 | 144/150 | 5 | 0.6855 / 0.2500 | 1828 / 3100 |
| Execução única · GPT-6.1 Terra v10 · médio | 50/50 | 50/50 | 0 | 0.7139 / 0.5404 | 2051 / 3240 |
| Execução única · GPT-6.2 Sol v10 · médio | 46/50 | 50/50 | 3 | 1.4050 / 1.5437 | 1143 / 2846 |
| Execução única · GPT-6.3 Astra v10 · médio | 44/50 | 50/50 | 5 | 6.0353 / 6.5902 | 1623 / 4881 |
| Linhas salvas · GPT-6 Luna v1 · médio | 0/120 | — | 12 | 0.0833 / 0.0546 | 4414 / 5192 |
| Linhas salvas · GPT-6 Luna v9 · médio | 103/120 | — | 15 | 0.0948 / 0.0612 | 5197 / 5881 |
| Linhas salvas · GPT-6 Luna v10 · médio | 95/120 | — | 5 | 0.0621 / 0.0277 | 2694 / 3023 |
| Linhas salvas · GPT-6 Luna v10 · alto | 103/120 | — | 5 | 0.0670 / 0.0325 | 2689 / 3199 |
| Linhas selecionadas · GPT-6 Luna v1 · médio | 41/80 | — | 5 | 0.0946 / 0.0687 | 5250 / 5803 |
| Linhas selecionadas · GPT-6 Luna v10 · médio | 80/80 | — | 0 | 0.0569 / 0.0251 | 1155 / 1409 |
| Linhas selecionadas · GPT-6.1 Terra v10 · baixo | 80/80 | — | 0 | 0.4996 / 0.1625 | 1175 / 1711 |
| Linhas selecionadas · GPT-6.1 Terra v10 · médio | 80/80 | — | 0 | 0.5110 / 0.1739 | 1488 / 1979 |
| Linhas selecionadas · GPT-6.2 Sol v10 · médio | 80/80 | — | 0 | 1.0108 / 0.8868 | 917 / 1692 |
| Linhas selecionadas · GPT-6.3 Astra v10 · médio | 80/80 | — | 0 | 4.2742 / 3.7779 | 1657 / 3279 |
| Tarefas anteriores · GPT-6 Luna v1 · médio | 25/150 | 142/150 | 21 | 0.0937 / 0.0516 | 2106 / 2886 |
| Tarefas anteriores · GPT-6 Luna v10 · médio | 145/150 | 133/150 | 15 | 0.0772 / 0.0346 | 1467 / 2018 |
| Tarefas anteriores · GPT-6.1 Terra v10 · médio | 148/150 | 147/150 | 2 | 0.6669 / 0.2159 | 1612 / 2716 |
| Dados de entrada revisados · GPT-6 Luna v11 · médio | 135/150 | 121/150 | 41 | 0.0900 / 0.0486 | 2307 / 2904 |
| Dados de entrada revisados · GPT-6.1 Terra v11 · médio | 150/150 | 147/150 | 3 | 0.7117 / 0.2762 | 2268 / 3436 |
| Verificação específica · GPT-6.1 Terra v12 · médio | 25/25 | 75/75 | 0 | 0.7320 / 0.1754 | 1400 / 2269 |
| Lacunas · GPT-6 Luna v1 · lista de números, nível médio | — | 41/60 | 16 | 0.1217 / 0.0655 | 2531 / 2821 |
| Lacunas · GPT-6.1 Terra v12 · médio | — | 60/60 | 0 | 0.8328 / 0.2793 | 1759 / 2426 |
| Lacunas · GPT-6 Luna v1 · linhas numeradas, nível médio | — | 44/60 | 15 | 0.1200 / 0.0597 | 2268 / 2633 |
| Lacunas · GPT-6 Luna v1 · posições vazias, nível médio | — | 50/60 | 10 | 0.1225 / 0.0624 | 2609 / 2922 |

- **Tarefas novas e execuções únicas.** As 100 perguntas abrangeram 1,015 linhas codificadas, 40 linhas sem indicação de prancha e 200 linhas descritas em texto. Verificamos 16 tipos de erro no preenchimento dos códigos. Reconstituímos os códigos, as posições das linhas e os cálculos de 50 tabelas de interpretação a partir dos dados fornecidos na v10. Testamos as cinco primeiras configurações três vezes por pergunta e as três seguintes uma vez cada. Nesse conjunto, aumentar apenas o nível de raciocínio fez pouca diferença para o GPT-6 Luna.
- **Linhas salvas e selecionadas.** No teste com linhas salvas, usamos 40 tabelas, três vezes cada. Dessas tabelas, 35 não tinham anotações ou incluíam situações que o editor normalmente restringe ou corrige. Em outro teste, usamos duas vezes por tabela o texto que o aplicativo produz ao selecionar linhas. A seleção abrangeu 120 das 280 linhas de 40 tabelas. Os resultados de 80/80 foram obtidos com a v10. Eles não estabelecem o desempenho da v12 nem isolam o efeito do modelo.
- **Tarefas anteriores e revisões.** Repetimos três vezes o conjunto anterior de 100 perguntas. Na comparação da v11, reutilizamos as 100 tarefas novas após corrigir a contagem de determinantes duplicados. As três falhas do GPT-6.1 Terra nessa comparação envolveram ZW em uma única tabela. Na v12, os dados fornecidos distinguem P de CP, ZW de Zf, X+% de Xu% e FD isolado de combinações que incluem um par. Comparamos as contagens por linha com os resultados da calculadora. Na verificação específica do GPT-6.1 Terra, repetimos 20 perguntas de desenvolvimento cinco vezes. Esse resultado é separado da comparação de 50 perguntas.
- **Lacunas.** Em 20 perguntas anteriores de interpretação com lacunas, repetidas três vezes, o processamento original da v3.0.1 obteve 45/60 aprovações, com 12 sinalizações de erro grave. Enviar uma lista separada com a numeração original das linhas piorou o resultado. Entre as alternativas com o GPT-6 Luna v1, o melhor resultado veio da preservação das posições vazias sem enviar seu conteúdo. Uma solicitação em coreano havia acionado indevidamente uma regra para baixo número de respostas. Após a correção dessa condição, as três respostas substitutas também foram aprovadas. A tabela usa as substitutas. O custo total inclui ambos os conjuntos.
- **Revisão automática.** Embaralhamos as respostas em grupos de até cinco. Um terceiro avaliador revisou 626 respostas, incluindo 130 casos de divergência, e alterou cinco avaliações em que os dois primeiros concordavam. Alguns modelos também avaliaram respostas que eles próprios geraram. Essa limitação se aplica mesmo aos resultados com aprovação em todas as respostas.

### Registro de solicitações e uso no estudo 7

| Função · modelo da API da OpenAI · nível de raciocínio | Chamadas | Entrada | Leitura / gravação no cache | Saída total, incluindo raciocínio | Parcela da saída usada no raciocínio | USD |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Geração de resposta · gpt-6-luna · alto | 420 | 2359950 | 1952042 / 406648 | 276731 | 223184 | 0.20884292 |
| Geração de resposta · gpt-6-luna · médio | 2803 | 17053738 | 13746953 / 3298376 | 1667942 | 1272202 | 1.38457843 |
| Geração de resposta · gpt-6.1-terra · baixo | 380 | 2185375 | 1768661 / 415574 | 53020 | 14739 | 0.87414055 |
| Geração de resposta · gpt-6.1-terra · médio | 1090 | 6574490 | 5216034 / 1355186 | 182435 | 68932 | 2.87022920 |
| Geração de resposta · gpt-6.2-sol · médio | 180 | 980221 | 70895 / 348373 | 25051 | 2000 | 2.25043800 |
| Geração de resposta · gpt-6.3-astra · médio | 330 | 1872184 | 339777 / 482814 | 78277 | 62 | 16.49187480 |
| Vetorização · text-embedding-3-large · não especificado | 275 | 846580 | 0 / 0 | 0 | 0 | 0.11005540 |
| Avaliação · gpt-6.1-terra · baixo | 1291 | 2386014 | 0 / 0 | 188186 | 65691 | 3.32694400 |
| Avaliação · gpt-6.2-sol · baixo | 1291 | 2495199 | 0 / 0 | 150805 | 193 | 6.49844800 |
| Avaliação · gpt-6.3-astra · médio | 357 | 504259 | 0 / 0 | 20375 | 3234 | 4.84907200 |

As 8,417 solicitações incluíram 5,203 gerações, 2,939 chamadas de avaliação e 275 chamadas de vetorização. Custaram cerca de USD 38.86462330. Verificações separadas do aplicativo com contas sintéticas e mais de um modelo incluíram 26 respostas dos assistentes e resumos intermediários, a um custo adicional de USD 0.048669. Nessas verificações, testamos localmente o envio das solicitações e o registro de uso. Não avaliamos assinaturas reais, sessões de usuários em produção nem desfechos clínicos.

## Identificação dos modelos e interpretação dos resultados

Usamos a API Responses da OpenAI nos experimentos de geração e avaliação. Solicitamos processamento Standard com a classe de serviço padrão. Nas comparações de pesquisa, conferimos os identificadores dos modelos, os níveis de raciocínio e as classes de serviço retornados quando havia registro. Nas comparações no aplicativo dos estudos 3 e 4, conferimos o modelo e a classe de serviço, sem registrar separadamente o nível de raciocínio retornado. Os níveis informados nesses estudos são os que solicitamos. Nas chamadas a Decisions para pesquisa, usamos o GPT-6 Luna para classificação. Não especificamos níveis de raciocínio nem classes de processamento próprios para a classificação e a vetorização. Não registramos versões dos modelos identificadas por data nem as versões exatas usadas pelo fornecedor.

Nos estudos 6 e 7, usamos a transmissão das respostas durante a geração, cache automático e os mesmos dois avaliadores de nível baixo de raciocínio e revisor de divergências de nível médio descritos no estudo 5. No estudo 6, também usamos o GPT-6.3 Astra com nível baixo para traduzir perguntas. A base de cálculo dos custos da API consta do estudo 4. As leituras e gravações no cache integram o total de entrada e têm tarifas próprias, distintas da tarifa de entrada comum. Os tokens de raciocínio estão incluídos na saída.

O Codex da OpenAI auxiliou no planejamento, na redação e nas verificações. O Claude Fable 5.2 da Anthropic (`claude-fable-5-2` via Claude Code 2.1.319) revisou o desenho dos estudos, as evidências e as limitações. O identificador do modelo informado pelo fornecedor coincidiu com o solicitado. Solicitamos nível alto de raciocínio e processamento Standard. Não registramos o nível de raciocínio retornado nem uma versão identificada por data. Não sabemos se houve cobranças adicionais de assinatura pela revisão editorial e da pesquisa. Esses valores ficam fora dos totais. A revisão por modelos e a aprovação em critérios automáticos não comprovam validade clínica.
