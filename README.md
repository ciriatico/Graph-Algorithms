# Graph Algorithms
Graph algorithms studied in the Graph Theory and Application (TAG - Teoria e Aplicação de Grafos) class at Universidade de Brasília (UnB) in the first semester of 2021.

## Available Algorithms

The notebooks are divided in two parts: "e1", where you can find more basic algorithms and applications of Graph Theory; and "e2", with more advanced algorithms and applications.

The algorithms are applied to graphs modeled as adcjacency lists - in most cases using sets with dicts.

You can see the list below of what is available in this repository:

### E1 Algorithms
 <ul>
  <li>Undirected Graph as Abstract Data Type (ADT)</li>
  <li>Depth First Search (DFS)</li>
  <li>Bron-Kerbosch Algorithm</li>
  <li>Local Clustering Coefficient and Average Clustering Coefficient</li>
  <li>Kahn Algorithm</li>
  <li>Kosaraju-Sharir Algorithm</li>
  <li>Topological Order (using DFS)</li>
</ul>

### E2 Algorithms
 <ul>
  <li>Breadth First Search (BFS)</li>
  <li>Bipartite Graph Detection</li>
  <li>Find Maximum Matching</li>
  <li>Find Minimum Cover Vertex</li>
  <li>Ford-Fulkerson Algorithm</li>
  <li>Gale-Shapley Algorithm (applied to hospitals and couples)</li>
  <li>Greedy Coloring Graph Algorithm</li>
  <li>Prim Algorithm</li>
</ul>

## Running

Requires Python 3.

```bash
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab notebooks
```

## License
[MIT](https://choosealicense.com/licenses/mit/)

---

> **About this version:** the original project was written without AI. On December 24, 2026, the repository was revitalized with the help of AI (Claude). [See the original version](https://github.com/ciriatico/Graph-Algorithms/tree/v1.0.0).
>
> What the AI did:
> - Fixed `kahn_algorithm.ipynb`, which no longer ran on Python 3.11+ (`random.sample` stopped accepting sets).
> - Ran every notebook on Python 3.12, and added `requirements.txt` and running instructions.
