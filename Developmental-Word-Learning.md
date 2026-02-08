# Developmental Word Learning

## Overview

Developmental word learning refers to the process by which children acquire vocabulary during early childhood. This article presents an analysis of word learning milestones based on the Wordbank dataset, which provides cross-linguistic data on children's productive vocabulary development.

## Dataset

The analysis is based on data from [Wordbank](https://wordbank.stanford.edu/), an open repository of developmental vocabulary data from the MacArthur-Bates Communicative Development Inventories (CDI). The CDI is a widely-used parent report instrument for assessing early language development.

**Source:** [Wordbank Instrument Data](https://wordbank.stanford.edu/data/?name=instrument_data)

## Key Findings

### Developmental Trajectory Overview

Our analysis of 750 unique productive words from the Wordbank dataset spans children aged **16-30 months**. The dataset includes:

- **920 children** at 16 months
- **974 children** at 24 months (peak)
- **772 children** at 30 months
- Over **2.1 million word production observations** across all ages

### Median Age of Word Acquisition

Rather than looking at when the earliest children produce words, we calculated the **median age** at which children typically produce each word. This provides a more accurate picture of developmental milestones:

| Median Age | Word Count | Percentage | Cumulative % |
|------------|------------|------------|--------------|
| 24 months  | 27 words   | 3.6%       | 3.6%         |
| 25 months  | 120 words  | 16.0%      | 19.6%        |
| 26 months  | 180 words  | 24.0%      | 43.6%        |
| 27 months  | 193 words  | 25.7%      | 69.3%        |
| 28 months  | 229 words  | 30.5%      | 99.9%        |
| 26.5 months| 1 word     | 0.1%       | 100.0%       |

**Key observation:** The bulk of word learning occurs between 25-28 months, with 28 months showing the largest number of words (229 words, or 30.5% of vocabulary).

### Earliest-Acquired Words (24 months median)

The 27 words with a median acquisition age of 24 months represent the earliest-learned vocabulary:

**Sound Effects and Early Vocalizations:**
- Animal sounds: "baa baa", "grrr", "meow", "moo", "quack quack", "woof woof"
- Vehicle sounds: "vroom", "choo choo"
- Expressions: "uh oh", "ouch", "yum yum"

**Basic Nouns:**
- Common objects: dog, duck, car, ball, book, shoe, eye, nose
- Food: banana, cookie
- People: baby, daddy, mommy

These words share characteristics that facilitate early learning:
- High frequency in child-directed speech
- Concrete, imageable referents
- Often accompanied by gestures or sounds
- Emotionally salient (animals, family members)

### Progressive Vocabulary Expansion

**25-26 months (300 words):**
At this stage, vocabulary expands to include:
- Extended animal vocabulary: bear, bird, cat, cow, bee, bunny, frog, horse
- Basic verbs: go, eat, drink, sleep
- Body parts: hand, foot, belly, mouth
- Household items: cup, spoon, chair, table

**27-28 months (422 words):**
Later-acquired words show increased abstraction and specificity:
- Less common animals: alligator, donkey, penguin, wolf, hen
- Action verbs: jump, run, throw, catch
- Abstract concepts: game, pretend, wish, if
- Specific objects: tricycle, helicopter, glue, pudding
- Clothing items: underpants, mittens

This progression reflects cognitive development enabling:
- **Categorization:** Understanding broader and narrower categories
- **Abstraction:** Grasping non-tangible concepts
- **Syntax:** Using words in complex sentence structures

## Theoretical Implications

### The Noun Bias in Early Vocabulary

The predominance of animal names and other concrete nouns in early productive vocabulary supports the well-documented **noun bias** in language acquisition. Several factors contribute to this pattern:

1. **Conceptual Accessibility:** Concrete objects are easier to perceive and conceptualize
2. **Referential Transparency:** Nouns often map more directly to observable referents
3. **Input Frequency:** Parents often emphasize object labels when interacting with young children
4. **Perceptual Salience:** Animals, in particular, are visually interesting and move, capturing children's attention

### Progression to Abstract Language

The gradual emergence of abstract vocabulary from 26-28 months marks an important developmental transition. Later-acquired words (median age 27-28 months) include mental state verbs and abstract concepts:

- **Mental state verbs:** pretend, wish, think, know
- **Temporal markers:** later, yesterday, tomorrow
- **Abstract concepts:** game, magic, idea
- **Social-emotional terms:** sorry, careful, gentle

This shift requires:

- **Theory of Mind:** Understanding internal mental states that cannot be directly observed
- **Temporal Reasoning:** Grasping past, present, and future
- **Abstract Reference:** Using words that don't map to concrete, visible objects
- **Syntactic Development:** Integrating these words into complex sentence structures

### The Vocabulary Spurt

The data shows a clear **vocabulary acceleration** from 25-28 months. The number of words learned increases dramatically:

- 24 months: 27 words (baseline)
- 25 months: 120 words (4.4× increase)
- 26 months: 180 words (continuing growth)
- 27 months: 193 words (peak rate)
- 28 months: 229 words (largest absolute number)

This pattern aligns with the well-documented "vocabulary spurt" or "naming explosion" that typically occurs around 18-24 months and continues through the third year of life. During this period, children:

- Learn new words at an accelerating rate
- Begin to understand that objects have names
- Show increased interest in labeling
- Demonstrate improved phonological memory

## Data Processing Methodology

The analysis was conducted on the Wordbank instrument dataset (633.7 MB CSV file containing 2.1+ million observations) using the following procedure:

### Dataset Structure

The raw data contains the following fields:
- `child_id`: Unique identifier for each child
- `age`: Child's age in months at assessment
- `item_definition`: The word or phrase (English gloss)
- `value`: Production status ("produces", "understands", empty, etc.)
- Additional metadata: category, item_kind, data_id, etc.

### Analysis Steps

1. **Data Loading:** Loaded the complete Wordbank instrument data CSV (633.7 MB)
2. **Filtering:** Selected only records where `value == "produces"` (indicating productive vocabulary)
3. **Aggregation:** Grouped all child-word observations by `item_definition` (the word/phrase)
4. **Statistical Calculation:** For each word, computed:
   - **First age:** Minimum age at which any child produced it
   - **Median age:** Median age across all children who produced it
   - **Mean age:** Average age across all children who produced it
   - **Last age:** Maximum age at which children produced it
   - **Production count:** Total number of children who produced it
5. **Sorting:** Ordered words by median age (primary) and mean age (secondary)

### Why Median Age?

We use **median age** rather than minimum age because:
- **Minimum age** reflects only the earliest precocious children (e.g., nearly all 750 words had *some* child produce them at 16 months)
- **Median age** shows when the typical child produces each word
- **Median** is robust to outliers and provides a better measure of developmental milestones

### Code

```nu
# Detailed analysis with statistical measures
open ~/Downloads/wordbank_instrument_data.csv
| where value == "produces"
| group-by item_definition
| items {|word, rows| {
    word: $word,
    first_age: ($rows | get age | math min),
    median_age: ($rows | get age | math median),
    mean_age: ($rows | get age | math avg | math round),
    last_age: ($rows | get age | math max),
    num_children_produced: ($rows | length)
  }}
| sort-by median_age mean_age
| save -f words_by_learning_age.csv
```

### Output File

The processed dataset is available at: **[words_by_learning_age.csv](data/words_by_learning_age.csv)**

This file contains all 750 words sorted by median acquisition age, with the following columns:
- `word`: The word or phrase (English gloss)
- `first_age`: Earliest age (months) at which any child produced it
- `median_age`: Median age (months) - typical acquisition age
- `mean_age`: Mean age (months) across all children
- `last_age`: Latest age (months) in dataset
- `num_children_produced`: Total number of children who produced the word

## Limitations

Several important limitations should be noted:

1. **Assessment Ages:** The dataset reflects specific assessment timepoints (16-30 months), not continuous monitoring of vocabulary growth
2. **Individual Variation:** Median ages mask substantial individual differences - some children acquire words much earlier or later than the median
3. **Cultural Context:** Data is primarily from English-speaking, typically Western populations; patterns may differ across languages and cultures
4. **Parent Report:** CDI data relies on parent reports, which may:
   - Underestimate vocabulary (parents may not observe all words the child knows)
   - Overestimate vocabulary (parents may report words the child doesn't fully produce)
   - Reflect reporting biases based on parents' expectations
5. **Sample Composition:** The number of children varies by age (from 350 to 974), which may affect reliability of median estimates at different ages
6. **Productive vs. Receptive Vocabulary:** This analysis focuses only on words children produce, not words they understand (receptive vocabulary is typically much larger)
7. **Words Included:** The CDI instrument includes only a fixed set of ~680 words chosen to represent early vocabulary, not all possible words children might learn

## Future Directions

### Conceptual Space Modeling

This developmental word learning data could inform conceptual space models by:

1. **Temporal Dimension:** Adding an acquisition age dimension to conceptual spaces
2. **Complexity Metrics:** Using age of acquisition as a proxy for conceptual complexity
3. **Category Structure:** Analyzing which semantic categories emerge earlier vs. later
4. **Developmental Trajectories:** Modeling how conceptual spaces expand and differentiate over time

### Cross-Linguistic Analysis

Wordbank includes data from multiple languages, enabling:
- Comparison of universal vs. language-specific acquisition patterns
- Analysis of how linguistic structure affects learning trajectories
- Identification of culturally-specific vs. universal early vocabulary

## References

- **Wordbank:** Frank, M. C., Braginsky, M., Yurovsky, D., & Marchman, V. A. (2017). Wordbank: An open repository for developmental vocabulary data. *Journal of Child Language*, 44(3), 677-694.
- **CDI:** Fenson, L., Dale, P. S., Reznick, J. S., Bates, E., Thal, D. J., Pethick, S. J., ... & Stiles, J. (1994). Variability in early communicative development. *Monographs of the Society for Research in Child Development*, 59(5), 1-185.

## See Also

- [Glossary](Glossary) - Core concepts in conceptual space theory
- [Wordbank Website](https://wordbank.stanford.edu/) - Source dataset and additional resources
