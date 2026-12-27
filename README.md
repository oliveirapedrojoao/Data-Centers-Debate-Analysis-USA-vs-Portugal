# Data centers no parlamento: Congresso dos EUA e Assembleia da República, 1957–2026

**Site:** https://oliveirapedrojoao.github.io/Data-Centers-Debate-Analysis-USA-vs-Portugal/

Este estudo mostra como os data centers entraram nos debates do Congresso dos EUA, a partir de 1957, e da Assembleia da República, a partir de 1984. Primeiro foram arquivo de ciência e ficheiro de cidadãos. Depois foram informática do Estado. Hoje são uma infraestrutura que consome energia e água.

O site conta a história e a política destes debates: as primeiras menções, o sentido da palavra em cada época, a votação de 2026 no Congresso, as 58 propostas e a rede de quem as subscreve, e o caso de Sines na Assembleia. Tem também uma comparação entre os dois países, as conclusões, a metodologia e a forma de citar.

> **English summary.** How data centers entered the debates of the U.S. Congress (since 1957) and of the Portuguese Assembleia da República (since 1984). Regular-expression searches found 1,362 U.S. interventions and 860 Portuguese passages. Each of the 250 U.S. interventions from 2025–26 and the 25 Portuguese plenary interventions from 2021–26 was read and coded for position (critical, conditional, favourable, neutral). The results are published as a static website in `docs/` with open CSV tables in `docs/dados/`.

| | Congresso dos EUA | Assembleia da República |
|---|---|---|
| Primeira menção | 30 ago. 1957, arquivo de geofísica | 22 maio 1984, arquivo dos serviços de informações |
| Corpus lido | Congressional Record, 1873–2026: 1516 M de palavras (Stanford) + 1157 M (govinfo) | Diário da Assembleia da República: 411 M de palavras (ParlamentoPT, 1976–2022) + 54 M (Democrac_IA, 2006–2026) |
| Intervenções ou passagens encontradas | 1362 intervenções | 860 passagens |
| Lidas e codificadas uma a uma | 250 intervenções de 2025–26 | 25 intervenções no plenário, 2021–26 |
| Propostas de lei analisadas | 58, de 2026 | — |

## Principais conclusões

1. **A polémica é mais antiga do que os edifícios.** A primeira disputa política sobre data centers foi sobre vigilância, nos dois países: em 1966 nos EUA (National Data Center) e em 1984 em Portugal (a «ficha do cidadão»).
2. **A mesma palavra tapou quatro objetos diferentes:** um arquivo de ciência, um ficheiro de cidadãos, a sala de computadores do Estado e a fábrica de computação.
3. **Nos EUA, o debate deixou de ser sobre construir ou não e passou a ser sobre quem paga.** A lei assinada a 3 de dezembro de 2026 faz os data centers suportarem o custo da energia e das ligações à rede de que precisam.
4. **A divisão não é só entre partidos.** Sanders e Hawley pedem moratórias, mas nenhuma das oito propostas bipartidárias é uma moratória.
5. **Em Portugal, a posição segue o lugar no Parlamento.** Quem governa defende o investimento, quem está na oposição critica-o. A energia e a água aparecem numa única troca entre o Livre e o Governo.
6. **O receio de 1966 e de 1984 não desapareceu.** Volta em 2024 e em 2026, à direita e à esquerda.

## Estrutura do repositório

```
.
├── docs/                    site estático (GitHub Pages: ramo main, pasta /docs)
│   ├── index.html           o ensaio: história, política, comparação, conclusões, metodologia, citação
│   ├── style.css            estilos
│   ├── app.js               gráficos (SVG feito à mão), filtros e botões
│   ├── data.js              dados agregados para os gráficos (window.DADOS)
│   ├── grain.png            textura de papel
│   ├── us_col_duo.png       recorte do Congressional Record, 30 ago. 1957, p. 16763
│   └── dados/               tabelas abertas (CSV) e licença dos dados
│       ├── eua_intervencoes_1957_2026.csv
│       ├── eua_discursos_2025_26.csv
│       ├── eua_discursos.json          os mesmos 251 discursos, para o explorador do site
│       ├── eua_propostas_2026.csv
│       ├── pt_passagens_1984_2026.csv
│       ├── pt_intervencoes_2021_26.csv
│       └── LICENSE                     CC BY 4.0
├── CITATION.cff             metadados de citação (botão «Cite this repository»)
├── LICENSE                  licença do código (MIT)
└── README.md
```

## Dicionário de dados

| Ficheiro | Linhas | Colunas |
|---|---:|---|
| `eua_intervencoes_1957_2026.csv` | 1362 | `data`, `ano`, `camara` (`House`, `Senate`), `tipo` (`speech`, `bill`, `amendment`, `extension`; `none` quando o corpus não o indica), `nome`, `partido`, `estado`, `sentido` (`ciencia`, `vigilancia`, `estado`, `infra`), `titulo`, `url` (govinfo, quando existe) |
| `eua_discursos_2025_26.csv` | 251 | `data`, `nome`, `partido`, `estado`, `camara`, `posicao` (crítica, com condições, favorável, neutra), `trecho`, `url` |
| `eua_propostas_2026.csv` | 58 | `numero`, `data`, `tipo` (medir e divulgar; território e regras locais; cortar apoios ou tributar; conta da luz e rede; promover ou proteger; moratória ou proibição), `proponente`, `partido`, `subscritores_iniciais`, `titulo_oficial`, `fonte` |
| `pt_passagens_1984_2026.csv` | 860 | `data`, `serie` (`I`, `II`, `II-A` a `II-E`, ou `por identificar`), `termo`, `orador`, `partido`, `sentido` (serviços de informações e vigilância; sigilo de militares e polícias; informática do Estado; infraestrutura e investimento), `trecho` |
| `pt_intervencoes_2021_26.csv` | 25 | `data`, `nome`, `partido`, `posicao`, `temas` (separados por `; `: `invest`, `just`, `amb`, `energia`, `habit`, `sober`, `publico`), `resumo`, `dar_i_serie_n`, `pagina`, `url` |

Os CSV estão em UTF-8, separados por vírgulas, com aspas onde é preciso.

## Metodologia, em resumo

1. **Busca.** Expressões regulares que toleram erros de digitalização. Em inglês: «data center», «datacenter», «data processing center», «server farm» e «hyperscale». Em português: «centro de dados», «centro de processamento de dados» e «data center». Os números dos EUA contam só «data center» e «datacenter».
2. **Unidade.** Nos EUA conta-se cada fala de um orador, proposta ou emenda, sem as repetições (foram retiradas 191). Em Portugal conta-se cada passagem. As 25 intervenções de 2021–26 juntam as passagens do mesmo orador na mesma sessão.
3. **Sentidos.** Nos EUA, primeiro decide o nome do centro e, se não chegar, um classificador (TF-IDF e regressão logística). Acertou em 89% de uma amostra de 80 intervenções relidas à mão. Em Portugal, os sentidos vêm de regras sobre o texto à volta, com correção manual dos casos duvidosos.
4. **Posições.** Todas as intervenções de 2025–26 nos EUA e de 2021–26 em Portugal foram lidas uma a uma: crítica, com condições, favorável ou neutra.
5. **Palavras e redes.** As palavras de cada época vêm do log-likelihood de Dunning. A rede de propostas liga cada proposta a quem a apresentou e a quem a subscreveu à data de entrada.
6. **Inteligência artificial.** A recolha, o código, a codificação das posições e a primeira redação foram feitos com o Claude (Anthropic), sob orientação do autor. Houve um só codificador. Cada linha das tabelas traz o trecho e a fonte, para que possa ser verificada.

A descrição completa, com os limites conhecidos, está na secção [Metodologia](https://oliveirapedrojoao.github.io/Data-Centers-Debate-Analysis-USA-vs-Portugal/#metodologia) do site.

## Ver o site localmente

```bash
git clone https://github.com/oliveirapedrojoao/Data-Centers-Debate-Analysis-USA-vs-Portugal
cd Data-Centers-Debate-Analysis-USA-vs-Portugal
python3 -m http.server -d docs      # abrir http://localhost:8000
```

**Publicar o site:** em *Settings → Pages*, escolha *Deploy from a branch*, o ramo `main` e a pasta `/docs`.

## Estado da disponibilização

| Componente | Estado |
|---|---|
| Site, gráficos e recorte da fonte citada | ✅ incluídos |
| Tabelas CSV (EUA e Portugal) | ✅ incluídas |
| Script de recolha e de empacotamento (`scripts/pack.py`, citado em `data.js`) | ⏳ por acrescentar |
| Depósito com DOI (Zenodo) | ⏳ por fazer |

## Fontes

- Gentzkow, M., Shapiro, J. M., & Taddy, M. (2018). *Congressional Record for the 43rd–114th Congresses: Parsed speeches and phrase counts* [Conjunto de dados]. Stanford Libraries. https://data.stanford.edu/congress_text (a licença ODC-By obriga à atribuição)
- U.S. Government Publishing Office. *Congressional Record* (edição diária). govinfo. https://www.govinfo.gov/app/collection/crec
- Lewis, J. B., Poole, K., Rosenthal, H., Boche, A., Rudkin, A., & Sonnet, L. (2026). *Voteview: Congressional roll-call votes database*. https://voteview.com/
- PORTULAN CLARIN. *ParlamentoPT* [Conjunto de dados]. https://huggingface.co/datasets/PORTULAN/parlamento-pt
- *Democrac_IA*, intervenções no plenário da Assembleia da República, a partir de https://debates.parlamento.pt/

## Como citar

> Oliveira, J. P. (2026). *Data centers no parlamento: Congresso dos EUA e Assembleia da República, 1957–2026* (Versão 1.0) [Site e conjunto de dados]. https://oliveirapedrojoao.github.io/Data-Centers-Debate-Analysis-USA-vs-Portugal/

```bibtex
@misc{oliveira2026datacenters,
  author  = {Oliveira, Jo{\~a}o Pedro},
  title   = {Data centers no parlamento: Congresso dos EUA e Assembleia da Rep{\'u}blica, 1957--2026},
  year    = {2026},
  month   = dec,
  version = {1.0},
  note    = {Site e conjunto de dados},
  url     = {https://oliveirapedrojoao.github.io/Data-Centers-Debate-Analysis-USA-vs-Portugal/}
}
```

Os metadados legíveis por máquina estão em [`CITATION.cff`](CITATION.cff).

## Licenças

- **Código** (`docs/index.html`, `docs/app.js`, `docs/style.css`): MIT, ver [`LICENSE`](LICENSE).
- **Dados derivados** (`docs/dados/`, `docs/data.js`): CC BY 4.0, ver [`docs/dados/LICENSE`](docs/dados/LICENSE).
- **Textos dos debates:** o Congressional Record é obra do governo federal dos EUA, em domínio público (17 U.S.C. § 105). O Diário da Assembleia da República é publicado pela Assembleia e é aqui citado com indicação da fonte.

## Ver também

[Cuba no Congresso dos EUA (1789–2026)](https://github.com/oliveirapedrojoao/USA-Congress-Debates-Analysis), estudo do mesmo autor feito com o mesmo método.
