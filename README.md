# Content Clustering with Embeddings

A Streamlit app that groups a site's pages into topic clusters. It runs K-means on Screaming Frog embeddings, names each cluster with AI, and flags outlier pages that sit far from the centre of their cluster.

## Inputs

- **Embeddings file**: Screaming Frog > Bulk Export > AI tab
- **Internal sheet**: needs an Address column. Title 1, Clicks and Impressions are detected when present.
- **API key** (optional): Gemini or OpenAI, used to give clusters plain English names. Clusters are still created without it.

## Settings

- **Number of clusters**: 15 by default. A good starting point is total pages divided by 20.
- **Auto detect cluster count**: uses silhouette scoring. Slower, but you do not have to guess.
- **Outlier sensitivity**: 2.0 standard deviations by default. Lower values flag more pages.
- **URL patterns to exclude**: pagination, filters, tag and author pages by default
- **Pages per cluster for naming**: 8 by default

## Output

- `content_clusters.csv`: every page with its cluster
- `content_outliers.csv`: outlier pages only, which are candidates to prune or rewrite

## Run it

```bash
pip install -r requirements.txt
streamlit run uc-4-cc.py
```

## Related apps

- [Internal Linking with Embeddings](https://github.com/brandvoxx/internal-linking-embeddings)
- [Keyword Mapping with Embeddings](https://github.com/brandvoxx/keyword-mapping-embeddings)
- [Content Clustering with Embeddings](https://github.com/brandvoxx/content-clustering-embeddings)
- [Hreflang Mapping with Embeddings](https://github.com/brandvoxx/hreflang-mapping-embeddings)
- [SF Semantic Analyzer](https://github.com/brandvoxx/sf-semantic-analyzer)

## License

MIT. See [LICENSE](LICENSE).
