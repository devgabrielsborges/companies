# Companies: Capital Social e Perfil Societário de Empresas Brasileiras

Trabalho final da disciplina **CE302: Elementos de Programação para Estatística** (Departamento de Estatística, UFPR). Análise de empresas brasileiras com capital social superior a R$ 150 mil. Composto por duas partes integradas:

* **Parte 1, Relatório Científico:** análise estatística em formato de artigo, escrita em Quarto.
* **Parte 2, Aplicativo Shiny:** exploração interativa dos mesmos resultados, organizada em 10 abas.

## Acesso Rápido

| Entrega | Link |
|:---|:---|
| Vídeo-Apresentação | [link para o vídeo](https://www.youtube.com/watch?v=nw1O82b1cWg) |
| Relatório científico (HTML) | [relatorio/relatorio.html](relatorio/relatorio.html) |
| Relatório científico (PDF) | [relatorio/relatorio.pdf](relatorio/relatorio.pdf) |
| Código do relatório | [relatorio/relatorio.qmd](relatorio/relatorio.qmd) |
| Aplicativo online (`shinyapps.io`) | https://gabrielsborges.shinyapps.io/companies-eda/ |
| Vídeo de apresentação (YouTube) | https://www.youtube.com/watch?v=nw1O82b1cWg |
| Banco de dados | Brazilian Companies ([TidyTuesday 2026-01-27](https://github.com/rfordatascience/tidytuesday/blob/main/data/2026/2026-01-27/readme.md)) |

## Equipe

* João Gabriel Farias Nascimento - GRR20261989
* Gabriel Souza Borges - 20264886

## Dados

Os dados vêm da edição de 27/01/2026 do projeto [TidyTuesday](https://github.com/rfordatascience/tidytuesday), com curadoria de Marcelo Silva, a partir do Cadastro Nacional da Pessoa Jurídica (CNPJ), publicado pela Receita Federal no Portal Brasileiro de Dados Abertos. A base contém o arquivo principal de empresas (`companies.csv`) e três tabelas auxiliares de códigos: natureza jurídica (`legal_nature.csv`), qualificação do responsável (`qualifications.csv`) e porte (`size.csv`). Na curadoria, foram mantidas apenas as empresas com capital social declarado acima de R$ 150.000.

## Relatório Científico

O relatório responde a quatro questões de pesquisa:

1. Como o capital social se distribui e quão concentrado ele é?
2. O capital social difere entre os portes de empresa?
3. O porte está associado ao perfil societário (natureza jurídica e qualificação do responsável)?
4. A razão social traz informação sobre a forma jurídica e o capital?

### Correspondência entre o relatório e o aplicativo

| Seção do relatório | Tema | Abas do aplicativo |
|:---|:---|:---|
| 3.1 | Distribuição e concentração do capital | 1, 2 e 7 |
| 3.2 | Capital social por porte | 3 e 9 |
| 3.3 | Perfil societário e porte | 4, 5 e 6 |
| 3.4 | Razão social | 8 |

## Arquitetura do Projeto

Toda a lógica de preparação e estatística está em módulos compartilhados na pasta `R/`, usados tanto pelo relatório quanto pelo aplicativo. Assim, os números apresentados no relatório e nas abas do aplicativo coincidem.

```text
data/raw/*.csv                    # Dados brutos (141.332 empresas e 3 tabelas auxiliares)
data/processed/companies_prep.rds # Cache preprocessado para inicialização em menos de 5 s
R/01_data_prep.R                  # Leitura, validação de integridade e criação de variáveis
R/02_stats_engine.R               # Motor estatístico (KPIs, quantis, Gini e Lorenz, Kruskal e Wallis, qui quadrado)
R/03_plot_helpers.R               # Paleta, formatadores no padrão brasileiro e helpers de plotly e DT
R/mod_tab_01.R .. mod_tab_10.R    # 10 módulos Shiny independentes (gráfico, tabela e seletores)
app.R                             # Ponto de entrada do aplicativo Shiny (tema bslib)
www/custom.css                    # Estilos do aplicativo
relatorio/relatorio.qmd           # Relatório científico (Parte 1), com HTML e PDF renderizados
relatorio/referencias.bib         # Referências bibliográficas
relatorio/abnt.csl                # Estilo de citação ABNT
notebooks/                        # Notebooks de extração e exploração inicial dos dados
specs/                            # Especificação do aplicativo
tests/testthat/                   # Testes unitários e smoke tests do Shiny
```

## As 10 Abas do Aplicativo Shiny

1. **Panorama Geral:** KPIs executivos e composição por porte.
2. **Capital Social:** distribuição em escala logarítmica ou linear, ECDF e tabela de quantis de P1 a P99.9.
3. **Porte Empresarial:** violino e boxplot comparativos, com estatísticas por porte.
4. **Natureza Jurídica:** ranking interativo das 22 naturezas jurídicas presentes (de 91 possíveis).
5. **Qualificação dos Sócios:** perfil das 13 qualificações observadas (de 68 possíveis) e porte modal.
6. **Associações:** mapa de calor dos resíduos padronizados de Pearson, teste qui quadrado e V de Cramér.
7. **Concentração e Valores Discrepantes:** curva de Lorenz, índice de Gini, participação do 1% com maior capital e tabela de valores discrepantes.
8. **Nomenclatura:** sufixos societários (`LTDA`, `S/A`, `EIRELI` etc.) e termos frequentes na razão social.
9. **Testes Estatísticos:** teste de Kruskal e Wallis com ε² e comparações par a par (Holm, Bonferroni ou BH).
10. **Explorador e Relatório:** busca detalhada em tabela `DT`, auditoria de domínio e exportação em CSV.

## Como Executar Localmente

### Pré-requisitos

* **R 4.2 ou superior**, com os pacotes `shiny`, `bslib`, `dplyr`, `ggplot2`, `plotly`, `DT`, `readr`, `stringr`, `forcats`, `scales`, `knitr`, `kableExtra`, `testthat` e `lintr`.
* **Quarto CLI**, para renderizar o relatório.
* **TinyTeX**, para gerar o PDF do relatório (`quarto install tinytex`).

### Comandos

```bash
# 1. Executar os testes automatizados
Rscript -e "testthat::test_dir('tests/testthat', stop_on_failure = TRUE)"

# 2. Verificar o estilo do código R
Rscript -e "lintr::lint_dir('R')"

# 3. Renderizar o relatório (gera o HTML e o PDF)
quarto render relatorio/relatorio.qmd

# 4. Iniciar o aplicativo Shiny localmente
Rscript -e "shiny::runApp('.', port = 3838, launch.browser = TRUE)"
```

## Publicação no `shinyapps.io`

Depois de configurar a conta e o token com `rsconnect::setAccountInfo(...)`:

```r
rsconnect::deployApp(
  appFiles = c("app.R", "R", "www", "data/processed/companies_prep.rds"),
  appName = "companies-eda"
)
```

## Uso de Inteligência Artificial

Ferramentas de inteligência artificial generativa foram usadas como apoio no desenvolvimento do projeto. A declaração completa e os prompts utilizados estão no final do [relatório científico](relatorio/relatorio.html).
