# Epicure — KAIKAKU.AI

**Type:** Ingredient embedding model family (not a chat LLM)  
**Released:** 2025  
**Source:** [epicure.kaikaku.ai](https://epicure.kaikaku.ai) · [HuggingFace](https://huggingface.co/kaikaku-ai)

## What it is

Three ingredient AI models trained on 4.14 million multilingual recipes across 7 languages. Rather than storing recipes, it learns the *structure* of cooking knowledge — ingredient relationships, substitutions, flavor affinities — as vector embeddings.

## Why it's interesting

- Multilingual corpus is 4× larger than predecessor FlavorGraph
- Navigate cooking knowledge mathematically (nearest neighbors in embedding space)
- Interactive ingredient map at epicure.kaikaku.ai — worth exploring

## Potential experiments

- [ ] Load Epicure embeddings, visualize ingredient clusters (UMAP/t-SNE)
- [ ] Explore Turkish ingredient neighborhood — what does it sit near?
- [ ] Ingredient substitution: query nearest neighbors for pantry swaps
- [ ] Cross-cuisine bridge ingredients — what connects Turkish and Japanese food?
