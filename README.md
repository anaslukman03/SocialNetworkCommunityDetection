# Social Network Community Detection: Louvain vs Girvan–Newman

Degree assignment (Data Mining, group project). It compares two community detection algorithms on a real-world social network: the **Facebook politician pages** graph.

**Group members:** Muhammad Fariz Izuddin, Anas Munzir, Alif Ikmal

## Dataset
`fb-pages-politician` (`.edges` / `.nodes`): **5,908 nodes**, **41,706 edges**, density 0.00239, average degree 14.12.

## What the notebook covers
- Network statistics: degree, average shortest path, path-length distribution
- Centrality: degree, betweenness, closeness, eigenvector
- Clustering: triangle counts and clustering coefficients
- Community detection with **Louvain** and **Girvan–Newman**, then a side-by-side comparison

## Results
| Method | Graph | Communities | Modularity | Time |
|---|---|---|---|---|
| Louvain | Full graph (5,908 nodes) | 29 | **0.868** | ~3.4 s |
| Girvan–Newman | 300-node sample | 4 | 0.057 | much slower |

On this dataset, Louvain scales much better and gives far clearer community separation.

## Tech
Python, NetworkX, python-louvain, pandas, NumPy, Matplotlib (Google Colab)

## Run it
Open `Data_Mining_Comparative_Analysis.ipynb` in Google Colab and upload `fb-pages-politician.edges` and `fb-pages-politician.nodes` when the notebook asks for them.
```bash
pip install networkx pandas numpy matplotlib python-louvain
```
