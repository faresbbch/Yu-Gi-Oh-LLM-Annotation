# Yu-Gi-Oh! Card Interaction Dataset

This repository contains a structured dataset of **directed interactions between Yu-Gi-Oh! cards**.  
The goal of the project is to represent how **Card A interacts with Card B** based on card effect text, card properties, and Yu-Gi-Oh! gameplay mechanics.

Each row in the dataset corresponds to an ordered pair of cards and a set of binary labels indicating whether a specific interaction exists between them, such as summoning, searching, destroying, targeting, buffing, negating, or protecting. The interaction annotations were generated using a **local LLM (`llama3.1:8b`)** guided by a detailed prompt and a controlled annotation framework.

---

## Project Overview

Yu-Gi-Oh! cards form a complex network of interactions.  
Some cards search others from the Deck, some Special Summon them from the Graveyard, some modify their ATK or DEF, and others destroy, negate, protect, or reference them through archetypes, attributes, levels, or monster types.

This project aim to convert those interactions into a **machine-readable relational dataset**.

Instead of treating cards as isolated objects, this repository models them as part of a **directed graph of gameplay relations**, where:

- **Card A** is the source card
- **Card B** is the target card
- each binary variable indicates whether a specific relation exists from **Card A → Card B**

The annotation process only evaluates the direction **from Card A to Card B**, and only assigns a relation when the interaction is clearly supported by the text of Card A and the properties of Card B.

Notice that this dataset does not include all all possible card interactions, since the number of card pairs grows quadratically with the number of cards (approximately $14,000^2$ i.e. $10^8$).

---

## Repository Structure

- **`interactions.csv`** — Main dataset containing card pairs and binary interaction labels. Each row contains `id_cardA`, `id_cardB`, and multiple binary variables indicating whether a relation is satisfied for that pair.
- **`automated_annotator.ipynb`** — Notebook used in the annotation workflow.
- **`prompt.txt`** — Prompting framework used to instruct the local LLM during annotation. It defines Yu-Gi-Oh! mechanics, relation types, validation rules, and output format.
- **`codebook.txt`** — Codebook describing the dataset structure and the meaning of each interaction variable.
- **`/Data`** — Contains a codebook and a *CSV* file corresponding to a [dataset of all existing Yu-Gi-Oh! cards](https://www.kaggle.com/datasets/faresbbch/all-yu-gi-oh-cards/data).
---

### Metadata

- **Date of data collection:** March 10, 2026
- **Date of publication:** April 16, 2026
- **Data source:** Local LLM `llama3.1:8b`  
- **Author:** Farès Blibeche

