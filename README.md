# rh-grh — outils et données d'analyse de la preuve Lean de RH/GRH d'Alpöge

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24697873.svg)](https://doi.org/10.5281/zenodo.24697873)

*Tools and data for exploring L. Alpöge's Lean proof of the Riemann hypothesis and of GRH for Dirichlet L-functions, read at the level of declarations: dependency closure, dominator tree, interface graph, instantiated applications. Documentation is in French; an English synthesis is available on the project site.*

Ce dépôt contient les outils et les données du projet de lecture structurelle de la preuve. Les textes sont publiés sur le site :

- **Page du projet** : <https://aleph1.fr/maths/rh-grh/>
- Synthèse : [français](https://aleph1.fr/maths/rh-grh/synthese.html) · [English](https://aleph1.fr/maths/rh-grh/synthese_en.html)
- Article de méthode, *Descendre le graphe : comment lire une preuve formelle de dix-sept millions de lignes* : <https://aleph1.fr/maths/rh-grh/article.html>

## Contenu

| Dossier | Contenu |
|---|---|
| [`tools/`](tools/) | Outils d'analyse de l'export (Python, bibliothèque standard, et `deps.c`). Mode d'emploi, limites et versions : [`tools/README.md`](tools/README.md). |
| [`analysis/`](analysis/) | Données tirées de l'export : épine dorsale, poids dominés, frontières de lecture, clauses inertes, extraits d'énoncés, et le carnet des lectures et contrôles [`raccords.md`](analysis/raccords.md), qui donne la commande de chaque résultat. |
| [`analysis/instantanes/`](analysis/instantanes/) | Instantané figé des outils et résultats cité par l'article, avec son manifeste SHA-256. |

Les outils lisent l'export NDJSON de la preuve publié par A. Sutherland (<https://math.mit.edu/~drew/grh/>), qui n'est pas dans ce dépôt. L'arbre des dominateurs (`decl_domtree.tsv.gz`, 28 Mo) est publié en [release GitHub](https://github.com/roza/roza.github.io/releases/tag/rh-grh-data-v1.0) ; il se place dans `analysis/`.

## Essai sans l'export

Les tests de non-régression qui ne demandent pas l'export tournent directement :

```sh
python3 tools/tests.py --rapide
```

## Licence

Le contenu de ce dépôt, outils et données, est sous licence MIT (voir [`LICENSE`](LICENSE)).

Les éléments de tiers gardent leur licence d'origine : les extraits d'énoncés Lean de la preuve d'Alpöge (`analysis/extraits/`), et les sources Lean de L. Sernau (Apache-2.0) dont `analysis/patches/` contient un patch. Les textes et figures publiés sur le site sont sous CC BY-NC 4.0.

## Citer, signaler une erreur

Pour citer ces outils, voir [`CITATION.cff`](CITATION.cff) ; archive Zenodo : <https://doi.org/10.5281/zenodo.24697873> (DOI de toutes les versions). Les erreurs et propositions de correction se signalent dans les [tickets de ce dépôt](https://github.com/roza/rh-grh/issues).

Auteur : Gérard Rozsavolgyi, avec Claude (Anthropic) ; relecture : ChatGPT (OpenAI).
