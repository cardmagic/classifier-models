# Classifier Models

Community repository of pre-trained models for the [classifier](https://github.com/cardmagic/classifier) gem.

## Using Models

```bash
# List available models
classifier models

# Download a model
classifier pull sms-spam-filter

# Use a model directly (downloads if needed)
classifier -r sms-spam-filter "You won a free iPhone"
# => spam

# Use from a different registry
classifier -r @other-user/models:sentiment "I love this!"
```

Models are not bundled with the gem. The first time you use a registry model, the CLI downloads it and caches it under `~/.classifier` (override with `CLASSIFIER_CACHE`). The default registry is `cardmagic/classifier-models` (override with `CLASSIFIER_REGISTRY`).

With a cold cache, the `sms-spam-filter` example above also prints the download lines, then `spam`:

```text
Downloading sms-spam-filter from cardmagic/classifier-models...
Saved to $CLASSIFIER_CACHE/models/sms-spam-filter.json
spam
```

The `Saved to` path is `$CLASSIFIER_CACHE/models/sms-spam-filter.json` when `CLASSIFIER_CACHE` is set, or `~/.classifier/models/sms-spam-filter.json` by default. Later runs print only `spam`.

## Available Models

The live catalog is [`models.json`](models.json). The table below lists every model currently in that file.

| Name | Type | Description | License | Commercial use | Dataset |
|------|------|-------------|---------|----------------|---------|
| `sms-spam-filter` | bayes | SMS spam detection trained on UCI SMS Spam Collection | CC BY 4.0 | yes | [UCI SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) |
| `imdb-sentiment` | bayes | Movie review sentiment analysis (positive/negative) | unverified | unverified | [dataset](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews) |
| `bbc-news` | bayes | News article topic classification (5 categories) | Research use only | no | [dataset](http://mlg.ucd.ie/datasets/bbc.html) |
| `language-detection` | bayes | Detect language of text (20 languages) | unverified | no | [dataset](https://huggingface.co/datasets/papluca/language-identification) |
| `imdb-sentiment-lr` | logistic_regression | Movie review sentiment using Logistic Regression | Research use only | no | [dataset](http://ai.stanford.edu/~amaas/data/sentiment/) |
| `imdb-sentiment-lsi` | lsi | Movie review sentiment using LSI (semantic similarity) | Research use only | no | [dataset](http://ai.stanford.edu/~amaas/data/sentiment/) |
| `imdb-sentiment-knn` | knn | Movie review sentiment using kNN (interpretable neighbors) | Research use only | no | [dataset](http://ai.stanford.edu/~amaas/data/sentiment/) |
| `ag-news` | bayes | News topic classification (World, Sports, Business, Sci/Tech) | Academic use | no | [dataset](https://github.com/mhjabreel/CharCnn_Keras/tree/master/data/ag_news_csv) |
| `emotion-detection` | bayes | Emotion classification (joy, love, sadness, anger, fear, surprise, neutral) | Apache 2.0 | unverified | [dataset](https://github.com/google-research/google-research/tree/master/goemotions) |
| `toxic-comments` | bayes | Toxic/offensive content detection | MIT | unverified | [dataset](https://github.com/t-davidson/hate-speech-and-offensive-language) |
| `sms-spam-filter-lr` | logistic_regression | SMS spam detection using Logistic Regression | CC BY 4.0 | yes | [UCI SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) |
| `bbc-news-lr` | logistic_regression | News topic classification using Logistic Regression | Research use only | no | [dataset](http://mlg.ucd.ie/datasets/bbc.html) |
| `ag-news-lr` | logistic_regression | News topic classification using Logistic Regression | Academic use | no | [dataset](https://github.com/mhjabreel/CharCnn_Keras/tree/master/data/ag_news_csv) |
| `emotion-detection-lr` | logistic_regression | Emotion classification using Logistic Regression | Apache 2.0 | unverified | [dataset](https://github.com/google-research/google-research/tree/master/goemotions) |
| `toxic-comments-lr` | logistic_regression | Toxic/offensive content detection using Logistic Regression | MIT | unverified | [dataset](https://github.com/t-davidson/hate-speech-and-offensive-language) |

## Contributing a Model

1. Train your classifier:
```bash
classifier train spam spam_corpus.txt
classifier train ham ham_corpus.txt
```

2. Submit via CLI:
```bash
classifier push ./classifier.json --name "my-model" --description "Description here"
```

Or manually:

1. Fork this repository
2. Add your model JSON to `models/`
3. Update `models.json` with metadata
4. Submit a pull request

### Model JSON Format

Models are standard classifier JSON exports:

```json
{
  "type": "bayes",
  "categories": ["spam", "ham"],
  "...classifier data..."
}
```

### models.json Entry

```json
{
  "my-model": {
    "description": "What this model classifies",
    "type": "bayes",
    "categories": ["cat1", "cat2"],
    "file": "models/my-model.json",
    "version": "1.0.0",
    "author": "github-username",
    "license": "unverified",
    "commercial_use": "unverified"
  }
}
```

## Creating Your Own Registry

Any GitHub repo with this structure works as a registry:

```
your-repo/
├── models/
│   └── your-model.json
└── models.json
```

Users can then use your models:
```bash
classifier -r @your-username/your-repo:your-model "text"
classifier pull @your-username/your-repo:your-model
classifier pull @your-username/your-repo  # all models
```

## Guidelines

- Models should be generally useful (not project-specific)
- Include clear descriptions
- Test before submitting
- No sensitive/private training data
- Reasonable file sizes (< 10MB preferred)

## License

The MIT License in [`LICENSE`](LICENSE) covers this repository's own files only (README, `AGENTS.md`, `CHANGELOG.md`, and the `models.json` catalog structure). It does not cover any training data or model weights. Each model's training data and weights keep the `license` and `commercial_use` values listed for that model in the table above and in [`models.json`](models.json).
