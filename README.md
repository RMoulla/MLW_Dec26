# MLW : MLOps

**Paris La Défense, du 9 au 11 décembre 2026**

[Support de formation (PDF)](MLW_Paris_9-11_decembre_2026.pdf)

## Travaux pratiques

| TP | Notebook | Colab |
| --- | --- | --- |
| Fine-tuning : Gemma 4 avec QLoRA sur MASSIVE | [Notebook](TP_Fine_Tuning.ipynb) | [Ouvrir dans Colab](https://colab.research.google.com/github/RMoulla/MLW_Dec26/blob/main/TP_Fine_Tuning.ipynb) |
| RAG : rechercher et citer des passages du support | [Notebook](TP_RAG.ipynb) | [Ouvrir dans Colab](https://colab.research.google.com/github/RMoulla/MLW_Dec26/blob/main/TP_RAG.ipynb) |
| Agents : assistant e-commerce avec LangChain et MCP | [Notebook](TP_Agents.ipynb) | [Ouvrir dans Colab](https://colab.research.google.com/github/RMoulla/MLW_Dec26/blob/main/TP_Agents.ipynb) |

- **Fine-tuning** : choisissez un GPU T4 dans Colab.
- **RAG** : téléchargez le support PDF ci-dessus et importez-le dans Colab sans le renommer.
- **Agents** : téléchargez [products.csv](products.csv) et importez-le à la demande du notebook. Le panier est simulé.

Pour le RAG et les agents, utilisez deux sessions Colab distinctes et renseignez votre propre clé `OPENAI_API_KEY` dans les secrets de Colab, jamais dans une cellule.

## Projet de la formation

Les fichiers du projet de prédiction du désabonnement client restent à la racine du dépôt, avec le jeu de données [customer_churn.csv](customer_churn.csv).
