# Análise da Rede email-EuAll — Teoria dos Grafos (UFBA 2026)

Trabalho Prático da disciplina MATA53 — Teoria dos Grafos  
Instituto de Computação, Universidade Federal da Bahia  
**Autor:** Arthur Batista

---

## Dataset

Baixe o arquivo `Email-EuAll.txt` em:  
https://snap.stanford.edu/data/email-EuAll.html

Coloque-o na pasta `data/` antes de executar qualquer notebook.

---

## Estrutura do Repositório

```
tdg-email-euall/
├── README.md
├── requirements.txt
├── data/
│   └── Email-EuAll.txt        ← baixar manualmente (ver acima)
├── output/                    ← gerado automaticamente pelos notebooks
│   ├── distribuicao_graus.png
│   ├── power_law_plot.png
│   ├── boxplot_robustez.png
│   ├── grafo_reduzido.png
│   └── grafo_amostrado_500.png
└── notebook/
    ├── 01_extracao_tratamento.ipynb   ← EXECUTAR PRIMEIRO
    ├── 02_analise_estrutural.ipynb
    ├── 03_algoritmos.ipynb
    ├── 04_redes_complexas.ipynb
    └── 05_visualizacao.ipynb
```

---

## Instalação

```bash
# Crie um ambiente virtual (recomendado)
python -m venv .venv
source .venv/bin/activate        # Linux/macOS
# .venv\Scripts\activate         # Windows

# Instale as dependências
pip install -r requirements.txt
```

---

## Como Executar

Execute os notebooks **na ordem numérica**. O notebook `01` gera o arquivo
`data/gcc_email_euall.graphml` que é consumido por todos os outros.

```bash
jupyter notebook
```

Abra os notebooks na interface do Jupyter na seguinte ordem:

| Ordem | Notebook | Conteúdo |
|---|---|---|
| 1 | `01_extracao_tratamento.ipynb` | Leitura, limpeza e geração da GCC |
| 2 | `02_analise_estrutural.ipynb` | Métricas estruturais — Parte I |
| 3 | `03_algoritmos.ipynb` | BFS, DFS, Dijkstra, Tarjan — Parte II |
| 4 | `04_redes_complexas.ipynb` | Small-world, Power Law, Robustez — Parte III |
| 5 | `05_visualizacao.ipynb` | Visualizações do grafo |

> **Nota:** Os notebooks 02–05 podem ser executados independentemente após o 01,
> pois carregam a GCC do arquivo `.graphml` em disco.

---

## Ambiente de Desenvolvimento

- Python 3.11
- Pop!_OS (Linux)
- Hardware: Lenovo LOQ 15IRX9 (i5-13450HX, 16GB DDR5)

---

## Referências

- SNAP Datasets: https://snap.stanford.edu/data/email-EuAll.html  
- igraph: https://igraph.org/python/  
- Barabási & Albert (1999). *Emergence of scaling in random networks.* Science.  
- Watts & Strogatz (1998). *Collective dynamics of 'small-world' networks.* Nature.
