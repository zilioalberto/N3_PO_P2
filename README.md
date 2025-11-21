## N3 - Pesquisa Operacional
## Professor Jaison
## Alunos:
# Alberto Zilio
# Roni Pereira

# Projeção de Desmatamento no Cerrado com Simulação de Monte Carlo


## 1. Objetivo

Este estudo tem como objetivo projetar a área total desmatada no bioma **Cerrado**, utilizando um modelo de tendência (regressão linear) combinado com simulação de Monte Carlo, e comparar as projeções obtidas com dados reais de desmatamento dos anos de 2024 e 2025.

## 2. Base de dados e preparação

- Fonte: base `br_inpe_prodes_municipio_bioma`, contendo dados por município, bioma e ano.
- As principais colunas utilizadas foram: `ano`, `bioma`, `area_total`, `desmatado`, `vegetacao_natural`, `nao_vegetacao_natural` e `hidrografia`.
- Foram criados indicadores derivados, como o percentual de área desmatada em relação à área total do município.
- Para o bioma Cerrado, as variáveis foram agregadas por ano, somando o desmatamento em todos os municípios.

A série anual agregada do Cerrado foi exportada em:

- `outputs/serie_cerrado_com_modelo.csv`

## 3. Modelo de tendência (regressão linear)

Foi ajustado um modelo de regressão linear simples do tipo:

\[ \text{desmatado\_total} = a \cdot \text{ano} + b + \varepsilon \]

onde:

- `a` (inclinação) ≈ **12162.8360**
- `b` (intercepto) ≈ **-23568162.8223**

Os resíduos do modelo (diferença entre valor observado e valor ajustado) foram armazenados e utilizados como fonte de variabilidade na simulação de Monte Carlo (bootstrap).

A figura abaixo mostra a série histórica observada e a linha de tendência:

![Regressão linear no Cerrado](outputs/cerrado_regressao_linear.png)

## 4. Projeções com simulação de Monte Carlo

Com base na regressão linear, foram projetados os valores médios esperados de desmatamento para anos futuros. Para incorporar a incerteza, foi aplicada a seguinte estratégia de simulação de Monte Carlo:

1. Para cada ano futuro, calcula-se o valor de tendência dado por `a * ano + b`.
2. Sorteia-se um resíduo histórico (com reposição) e soma-se à tendência, obtendo um valor simulado de desmatamento.
3. Repete-se o processo para um grande número de simulações (por exemplo, 5.000 cenários).
4. Para cada ano futuro, calcula-se a média, mediana e intervalos de confiança (5%–95%) dos valores simulados.

A figura abaixo apresenta a série histórica observada, a projeção média e o intervalo de incerteza (5%–95%):

![Projeções Monte Carlo](outputs/cerrado_projecoes_monte_carlo.png)

O resumo numérico das projeções por ano foi exportado para:

- `outputs/resumo_projecoes_cerrado.csv`

## 5. Validação com dados reais de 2024 e 2025

Para avaliar a aderência do modelo, as projeções foram comparadas com dados reais de desmatamento do Cerrado para os anos de 2024 e 2025, obtidos a partir do PRODES. Primeiro, foram considerados os incrementos anuais divulgados (em km²), que foram somados ao total acumulado de desmatamento até 2023 para obter uma estimativa de área total desmatada em 2024 e 2025.

Esses valores foram organizados na tabela `totais_reais_cerrado_2024_2025.csv` e comparados com a distribuição de resultados simulados para os mesmos anos.

A figura abaixo mostra o intervalo de incerteza do modelo e os valores reais observados para 2024 e 2025:

![Comparação 2024–2025 Monte Carlo x Real](outputs/cerrado_comp_2024_2025_montecarlo_vs_real.png)

Também foi gerado um gráfico com a série histórica, as projeções para os anos futuros e os pontos reais de 2024 e 2025:

![Histórico, projeções e valores reais](outputs/cerrado_hist_projecoes_e_reais.png)

A tabela a seguir resume, para 2024 e 2025, os valores reais e as estatísticas simuladas (média, quantis e posicionamento do valor real na distribuição):

|   ano |   real_total_km2 |   media_sim_km2 |   q5_sim_km2 |   q50_sim_km2 |   q95_sim_km2 |   percentil_do_real |
|------:|-----------------:|----------------:|-------------:|--------------:|--------------:|--------------------:|
|  2024 |      1.02532e+06 |     1.04907e+06 |  1.01244e+06 |   1.05562e+06 |   1.07099e+06 |              0.088  |
|  2025 |      1.03256e+06 |     1.06201e+06 |  1.0246e+06  |   1.07245e+06 |   1.08316e+06 |              0.0824 |

## 6. Discussão e conclusões

- O uso combinado de regressão linear com simulação de Monte Carlo permitiu quantificar não apenas um valor pontual de projeção, mas uma **distribuição de possíveis valores de desmatamento** para o Cerrado em anos futuros.
- A comparação com os dados reais de 2024 e 2025 permite avaliar se o modelo tende a **subestimar** ou **superestimar** o desmatamento, bem como verificar se os valores observados caem dentro dos intervalos de confiança simulados.
- A partir das probabilidades de ultrapassagem do limite de alerta (baseado no percentil 75% histórico), é possível discutir o risco de que o desmatamento futuro permaneça em patamares elevados.
- O método pode ser refinado incorporando outros tipos de modelos (por exemplo, séries temporais mais complexas, efeitos de políticas públicas, variáveis climáticas) e também pode ser aplicado a outros biomas.

