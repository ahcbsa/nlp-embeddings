NLP + Embeddings Demo

Este repositório mostra como funcionam **Embeddings + Similaridade** aplicados ao caso das *hashtags do Instagram*.

## Conteúdo

- `nlp_embeddings_hashtags.ipynb` — Notebook com:
  1. **Instalação de dependências** (`pip install ...`)
  2. Exemplo prático com **LangChain + FAISS**
  3. Baseline didático com **TF-IDF + Cosseno**
  4. Exemplo de `similarity_search_with_score` mostrando valores de similaridade

## Como usar

1. Abra o notebook no Jupyter/VSCode/Colab.
2. Execute a primeira célula (`INSTALL DEPENDENCIES`) para garantir todas as libs instaladas.
3. Rode as células em ordem. Exemplos de saída:

```
POST: Treino de 10km hoje de manhã. Foco para a meia maratona!
→ ['#maratona', '#treino', '#corridaderua', '#nike', '#endurance']

* [SIM=0.812] #maratona {}
* [SIM=0.799] #treino {}
...
```

## Dependências

- numpy, pandas, scikit-learn  
- sentence-transformers, transformers, torch  
- faiss-cpu  
- langchain-community  

Instaladas automaticamente pela primeira célula.

## Licença

MIT — uso livre com atribuição.
