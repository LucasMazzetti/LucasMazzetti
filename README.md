<p align="center">
  <img src="assets/banner.svg" alt="Lucas Mazzetti — Economia, dados e computação científica" width="100%" />
</p>

<p align="center">
  <strong>🇧🇷 Português</strong> &nbsp; | &nbsp; <a href="https://github.com/LucasMazzetti/LucasMazzetti/blob/main/README.en.md">🇺🇸 English</a>
</p>

<h1 align="center">Lucas Sanábio Mazzetti Ferreira</h1>
<p align="center">
  <strong>Ciências Econômicas · UFJF | Econometria · Economia Quantitativa · Ciência de Dados</strong>
</p>
<p align="center">
  <a href="#sobre-mim">Sobre mim</a> ·
  <a href="#pesquisa-em-destaque">Pesquisa</a> ·
  <a href="#projetos-e-agenda-de-pesquisa">Projetos</a> ·
  <a href="#ferramentas-e-métodos">Ferramentas</a> ·
  <a href="#contato-e-colaboração">Contato</a>
</p>

---

## Sobre mim

Sou graduando em Ciências Econômicas na Universidade Federal de Juiz de Fora (UFJF), com interesse na interseção entre teoria econômica, métodos quantitativos e computação científica.

Busco desenvolver uma formação que combine fundamentos teóricos, matemática, estatística, econometria e programação para investigar questões econômicas, especialmente relacionadas à economia brasileira, à inflação, à estrutura produtiva e à distribuição de renda.

Tenho como objetivo aprofundar minha trajetória em pesquisa e seguir para a pós-graduação em Economia. Paralelamente, desenvolvo projetos de software e automação que aproximam a análise de dados de problemas concretos.

> Compreender a economia por meio da teoria, dos dados e da computação.

<details>
<summary><strong>Interesses acadêmicos e questões de pesquisa</strong></summary>

| Área | Temas de interesse |
| :--- | :--- |
| Econometria e estatística | Inferência, séries temporais, avaliação de previsões e validação empírica |
| Macroeconomia | Inflação, política monetária, atividade econômica e indicadores |
| Economia política quantitativa | Distribuição de renda, concentração econômica e poder de mercado |
| Desenvolvimento econômico | Estrutura produtiva, encadeamentos setoriais e economia brasileira |
| História econômica | Formação econômica do Brasil e da América Latina |
| Computação científica | Dados públicos, modelagem, automação e reprodutibilidade |

</details>

## Pesquisa em destaque

### [Previsão do IPCA mensal — IMECD](https://github.com/LucasMazzetti/imecd)

**Projeto acadêmico · Pesquisa empírica · Etapa 3 documentada**

Investigação sobre a capacidade de modelos de machine learning de superar modelos estatísticos tradicionais na previsão da inflação mensal brasileira, utilizando dados do IBGE/SIDRA e protocolos de avaliação fora da amostra com controle contra vazamento temporal.

| Modelos avaliados | Horizontes (meses) | Janelas | Previsões |
| :---: | :---: | :---: | :---: |
| **7** | **1, 2, 3, 6 e 12** | **2** | **10.080** |

**Resultado da Etapa 3:** não foi encontrada evidência estatística de diferença entre Ridge/Random Forest e o benchmark AR-sazonal nas 20 comparações, conforme o critério pré-registrado (Diebold–Mariano/HLN com ajuste de Holm). O experimento utiliza apenas o histórico do IPCA; o resultado não implica que machine learning seja inferior em outros contextos ou com outras informações.

<p align="center">
  <img src="assets/ipca-resultados.svg" width="100%" alt="Razões de RMSE de Ridge e Random Forest relativas ao AR-sazonal: de 1,009 a 1,087; p-valores ajustados entre 0,289 e 1,000" />
</p>

**Explore o projeto:** [Repositório](https://github.com/LucasMazzetti/imecd) · [Artigo da Etapa 3](https://github.com/LucasMazzetti/imecd/blob/main/article/entrega_etapa3/artigo_etapa3.pdf) · [Notebook de reprodução](https://github.com/LucasMazzetti/imecd/blob/main/notebooks/03_reproducao_do_autor.ipynb) · [Resultados](https://github.com/LucasMazzetti/imecd/tree/main/results) · [Decisões metodológicas](https://github.com/LucasMazzetti/imecd/blob/main/docs/diario_decisoes.md)

<details>
<summary><strong>Metodologia, transparência e reprodutibilidade</strong></summary>

- Série mensal de IPCA, 2005–2025; alvos da Etapa 3 de 2014–2025.
- Janelas expansiva e deslizante; comparação fora da amostra.
- Métricas de erro, testes de Diebold–Mariano com correção HLN e ajuste de Holm.
- Dados congelados com verificação de integridade, decisões pré-registradas, testes automáticos e verificador independente.
- Uso de IA generativa documentado no [registro de uso de IA](https://github.com/LucasMazzetti/imecd/blob/main/docs/registro_uso_ia.md), distinguindo implementação assistida, verificação e responsabilidade pelas decisões metodológicas e interpretações.
- Trabalho de graduação; não apresentado como artigo publicado em periódico.

</details>

## Projetos e agenda de pesquisa

| Projeto | Finalidade | Situação |
| :--- | :--- | :--- |
| [IMECD — Previsão do IPCA](https://github.com/LucasMazzetti/imecd) | Comparação empírica de modelos de previsão da inflação | Repositório público; Etapa 3 documentada |
| `macro_value_engine` | Infraestrutura científica em Python para estudos de economia política quantitativa brasileira | Agenda de pesquisa em planejamento |
| `ATARA` | Automação e orquestração de fluxos de desenvolvimento assistidos por IA, com testes e rastreabilidade | Em desenvolvimento; repositório privado |

<details>
<summary><strong>Agenda científica — macro_value_engine</strong></summary>

Proposta de infraestrutura computacional modular e auditável para investigar a economia brasileira a partir de dados públicos. Linhas previstas:

- Matrizes insumo-produto e encadeamentos setoriais.
- Distribuição de renda e desigualdade.
- Concentração empregadora e poder de monopsônio.
- Condições financeiras e excedente econômico.
- Políticas distributivas e jornada de trabalho.

A agenda é prospectiva: não representa artigos publicados nem resultados já obtidos.

</details>

<details>
<summary><strong>Projetos tecnológicos e aplicações futuras</strong></summary>

Além da pesquisa econômica, tenho interesse em desenvolver soluções de automação, análise de dados e apoio à tomada de decisão. Entre as ideias em avaliação estão plataformas de inteligência econômica, ferramentas de gestão para pequenos negócios e sistemas de apoio a processos operacionais. Esses projetos são complementares à minha trajetória acadêmica.

</details>

## Ferramentas e métodos

<p align="center">
  <img src="assets/ferramentas.svg" width="100%" alt="Ferramentas: Python, NumPy, pandas, Matplotlib, Jupyter e Git" />
</p>

| Eixo | Prática e formação |
| :--- | :--- |
| Programação e dados | Python, NumPy, pandas, Matplotlib, Jupyter |
| Modelagem | Séries temporais, regressão, machine learning aplicado e avaliação de previsões |
| Engenharia de pesquisa | Git, ambientes reproduzíveis, testes, documentação e auditoria de resultados |
| Desenvolvimento assistido | Ferramentas de IA generativa, com revisão crítica, testes e declaração de uso |

## Formação em andamento

Atualmente, estou aprofundando minha formação em microeconomia, macroeconomia, econometria, contabilidade social e matemática aplicada à Economia. Tenho interesse em oportunidades de iniciação científica, colaboração em projetos de pesquisa e preparação para a pós-graduação.

## Contato e colaboração

Estou aberto a conversar sobre pesquisa econômica, ciência de dados, computação científica e desenvolvimento de ferramentas de análise.

<p align="center">
  <a href="https://github.com/LucasMazzetti">GitHub · @LucasMazzetti</a>
</p>

<!-- Acrescente aqui apenas os links públicos que você quiser divulgar: LinkedIn, Lattes, e-mail acadêmico, ORCID. -->

---

<sub>Economia · Métodos quantitativos · Computação científica | Juiz de Fora, Brasil</sub>
