# Estrutura do Projeto

O projeto está organizado em uma estrutura modular, desenvolvida em LaTeX, com o objetivo de facilitar a manutenção, a organização dos conteúdos, a rastreabilidade das alterações e a reprodutibilidade do trabalho.

A organização separa os arquivos-fonte de cada etapa do projeto, os recursos gráficos, as tabelas, os resultados e os arquivos auxiliares gerados durante a compilação.

## 1. Organização dos diretórios

| Diretório | Descrição |
|---|---|
| `Imagens/` | Armazena imagens utilizadas na composição e documentação do projeto. |
| `Tabelas/` | Reúne arquivos e recursos utilizados na elaboração das tabelas. |
| `figuras/` | Contém gráficos, figuras e demais elementos visuais do trabalho. |
| `resultados/` | Armazena os resultados produzidos durante as etapas de análise e modelagem. |

## 2. Arquivos-fonte do projeto

Os arquivos `.tex` estão divididos em módulos independentes, permitindo a organização e o desenvolvimento de cada etapa do trabalho.

| Arquivo | Descrição |
|---|---|
| `00-Main.tex` | Documento principal, responsável por integrar os módulos e controlar a compilação do projeto. |
| `00-Projeto.tex` | Apresentação e contextualização geral do projeto. |
| `00-Tabela.tex` | Estrutura de organização das tabelas. |
| `01-Introducao.tex` | Introdução e contextualização do trabalho. |
| `02-Fontes-e-Dados.tex` | Descrição das fontes de informação e dos conjuntos de dados utilizados. |
| `03-Tratamento-e-Auditoria.tex` | Documentação dos procedimentos de tratamento dos dados e auditoria. |
| `04-Base-Consolidada.tex` | Apresentação da base de dados consolidada. |
| `06-Modelagem.tex` | Desenvolvimento dos procedimentos de modelagem. |
| `07-Diagnostico-Modelo.tex` | Avaliação e diagnóstico dos modelos desenvolvidos. |
| `08-Resultados.tex` | Apresentação e discussão dos resultados obtidos. |
| `10-Apendice-Codigos-R.tex` | Apêndice destinado à documentação e apresentação dos códigos desenvolvidos em R. |
| `README.md` | Documento de apresentação do repositório, contendo informações sobre sua estrutura e organização. |

## 3. Arquivos de compilação e documentação

Durante a compilação do documento em LaTeX, são gerados automaticamente arquivos auxiliares utilizados pelo mecanismo de compilação.

Entre as extensões presentes no repositório, destacam-se:

- `.aux`: informações auxiliares, referências cruzadas e estrutura do documento.
- `.bbl` e `.blg`: arquivos relacionados ao processamento das referências bibliográficas.
- `.fdb_latexmk` e `.fls`: controle de dependências e arquivos utilizados na compilação.
- `.lof`: lista de figuras.
- `.lot`: lista de tabelas.
- `.log`: registro de mensagens, avisos e erros da compilação.
- `.synctex.gz`: informações de sincronização entre o código-fonte e o documento PDF.
- `.toc`: estrutura e conteúdo do sumário.
- `.pdf`: documento final gerado após a compilação.

Também podem ser encontrados arquivos temporários gerados por diferentes processos de compilação, como arquivos `.fls` identificados pelo prefixo `pdflatex`.

## 4. Organização e versionamento

A estrutura modular permite que cada etapa do projeto seja desenvolvida, revisada e atualizada individualmente, mantendo a integração por meio do documento principal.

O versionamento utilizando Git possibilita acompanhar o histórico de alterações, preservar a evolução dos arquivos-fonte e facilitar a colaboração e a rastreabilidade do desenvolvimento.

Os arquivos-fonte constituem a base principal do projeto, enquanto os arquivos auxiliares e o documento PDF representam os artefatos gerados durante o processo de compilação.
5. Códigos e Desenvolvimento em R

O desenvolvimento computacional do projeto foi realizado utilizando a linguagem R, contemplando as etapas de preparação dos dados, construção das bases analíticas, exploração estatística, estimação dos modelos e avaliação dos resultados.

Para manter a organização do repositório principal, os códigos-fonte foram agrupados e disponibilizados em um arquivo compactado (Codigos-R.zip), localizado no diretório Codigos-R/.

5.1. Estrutura metodológica do desenvolvimento

O desenvolvimento foi organizado em etapas sequenciais, seguindo o fluxo metodológico da análise estatística:

Etapa 1 – Obtenção e preparação dos dados

Identificação e utilização das fontes de dados da PNAD Contínua.

Importação dos conjuntos de dados para o ambiente R.

Seleção das variáveis relevantes para os objetivos da pesquisa.

Verificação da consistência e estrutura dos dados.

Etapa 2 – Tratamento e auditoria

Tratamento de valores ausentes e inconsistências.

Adequação dos tipos e formatos das variáveis.

Preparação das variáveis categóricas e quantitativas.

Verificação da integridade das informações utilizadas nas análises.

Etapa 3 – Construção da base consolidada

Integração e organização das informações necessárias.

Definição das variáveis utilizadas em cada eixo analítico.

Estruturação das bases destinadas à modelagem da informalidade e da renda.

Etapa 4 – Análise exploratória e modelagem estatística

Foram desenvolvidas duas abordagens distintas, respeitando as características das variáveis resposta e as respectivas distribuições probabilísticas.

Modelo de Informalidade: aplicação da regressão logística, considerando a natureza binária da variável resposta e a utilização da função de ligação logit.

Modelo de Renda: aplicação da regressão Gamma, considerando a natureza positiva e contínua da variável resposta e a especificação da função de ligação adotada no modelo.

Etapa 5 – Diagnóstico e avaliação dos modelos

Avaliação da significância estatística dos parâmetros.

Análise de estimativas e interpretação dos coeficientes.

Avaliação da deviance e dos critérios de informação, incluindo AIC.

Análise de resíduos e identificação de possíveis inadequações.

Verificação dos pressupostos e da qualidade de ajuste dos modelos.

Etapa 6 – Consolidação dos resultados

Organização das estimativas e medidas de desempenho.

Geração de tabelas e representações gráficas.

Interpretação dos resultados à luz dos objetivos da pesquisa.

Integração dos resultados computacionais à documentação final em LaTeX.

5.2. Organização e reprodutibilidade

A disponibilização dos códigos em arquivo compactado permite preservar os scripts utilizados no desenvolvimento computacional sem sobrecarregar a estrutura principal do repositório.

A separação entre os códigos-fonte em R e a documentação em LaTeX também permite distinguir a implementação computacional da apresentação metodológica e dos resultados.

O desenvolvimento foi estruturado de maneira a manter a rastreabilidade das etapas analíticas, possibilitando a consulta aos procedimentos adotados e a reprodução das análises, desde que disponíveis os dados de entrada e as dependências necessárias.

5.3. Relação entre implementação e documentação

Os códigos em R constituem a implementação computacional das etapas descritas nos capítulos do documento principal:

Documentação

Implementação

Fontes e Dados

Importação e identificação das bases da PNAD Contínua.

Tratamento e Auditoria

Preparação, limpeza e validação dos dados.

Base Consolidada

Construção das bases analíticas.

Modelagem

Estimação dos modelos Logístico e Gamma.

Diagnóstico do Modelo

Avaliação estatística e análise dos resíduos.

Resultados

Consolidação, visualização e interpretação dos resultados.

Apêndice de Códigos R

Referência e documentação da implementação computacional.
