# Korean Restaurant Review Metaphor Dataset

## Overview

This dataset contains human-annotated Korean restaurant reviews for conceptual metaphor identification. It was constructed for the study "Conceptual Metaphors in Korean Restaurant Reviews: An LLM-Based Analysis" (target venue: *Metaphor and Symbol*).

## Files

### `ground_truth.csv` (517 rows × 2 columns)

Sentence-level binary labels used as input for the LLM metaphor identification experiments.

| Column | Description |
|---|---|
| `Sentence` | Korean restaurant review sentence |
| `has_metaphor` | `Y` if the sentence contains at least one metaphorical expression; `N` otherwise |

- **Y (metaphorical):** 98 sentences
- **N (non-metaphorical):** 419 sentences

This file was derived from `annotation.csv` by grouping on `Sentence` and assigning `Y` if any token-level annotation in that sentence was marked `M` (metaphorical).

### `annotation.csv` (1,144 rows × 5 columns)

Token-level annotation with target expressions, semantic tags, and conceptual metaphor source domains.

| Column | Description |
|---|---|
| `Sentence` | Korean restaurant review sentence |
| `Expression` | The annotated expression within the sentence |
| `Target` | Semantic category of the expression (10 categories; see below) |
| `Type` | `L` (literal) or `M` (metaphorical) |
| `Source` | Source domain of the conceptual metaphor (populated when a conceptual metaphor mapping is identified) |

**Target categories (10):** FOOD, TASTE, KINDNESS, RESTAURANT, COST-EFFECTIVENESS, SERVICE, PRICE, ATMOSPHERE, MENU, ORDER

**Source domains (42):** ALIVE, AUTHENTICITY, BEHAVIOR, BOMB, CALCULATION, CELEBRITY, CONTAINER, CRAFT, CRIME, CRIMINAL, DRUG, EDUCATION, EFFORT, EMOTION, EXPERIENCE, FIGURE, FOOD, GAMBLING, HEAVEN, HUMAN, ILLNESS, INGESTION, LANGUAGE, LIFE, MEDICINE, MENTAL STATE, MONEY, MOVEMENT, NOSTALGIA, PERSONALITY, PHYSICAL, PHYSICAL RELEASE, PLACE, QUANTITY, SOUND, TEMPERATURE, TEST, TIME, TRASH, TREASURE, VISUAL, WEIGHT

## Relationship Between Files

One sentence in `ground_truth.csv` corresponds to one or more rows in `annotation.csv` (one row per annotated target expression). The mapping logic:

```python
# annotation.csv → ground_truth.csv
df['has_metaphor'] = df['Type'].replace({'L': 'N', 'M': 'Y'})
result = df.groupby('Sentence', as_index=False).agg({
    'has_metaphor': lambda x: 'Y' if 'Y' in x.values else 'N'
})
```

## Filtering: CMT-Mapped Subset

To extract only rows with explicit conceptual metaphor source domain mappings:

```python
cmt_subset = annotation[annotation['Source'].notna()]  # 226 rows, 107 unique sentences
```

## Notes

- All review texts are in Korean, collected from publicly available online restaurant review platforms.
- Inter-annotator agreement (IAA) metrics are discussed in the accompanying paper.
- This dataset is shared for research purposes in conjunction with the above-mentioned study.

## Data Source

The raw restaurant review corpus was sourced from Hwang (2024): https://github.com/Chaemin-Hwang/24-1_DSL_Modeling_NLP2_Restaurant_Review_Sentiment_Analysis