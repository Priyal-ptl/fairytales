# The Hidden Mathematics of Storytelling

A data analysis of the Grimm fairy tales. I wanted to know whether the recurring shapes people talk about in folklore — royalty, magic, a journey, a return — actually show up in the text, and whether one event makes another more likely.

The working analysis is in [grimms-fairytales.ipynb](grimms-fairytales.ipynb). The corpus is [grimms_fairytales.csv](grimms_fairytales.csv), 63 tales with a title and the full text (source: Kaggle).

## The idea

Folklorist Vladimir Propp argued that fairy tales are not just similar in mood. They are built from a shared set of narrative functions: someone leaves, a warning is broken, a villain appears, the hero departs, help arrives, there is a struggle, a victory, a return, sometimes a wedding. The themes change. The order of events is what repeats.

That is a strong claim, and it is testable if you are willing to be crude about it. I treated the Grimm corpus as a dataset and asked two questions.

1. Which motifs are actually common, both as raw mentions and as a presence/absence across stories?
2. Once an event has happened, what tends to happen next?

The second question is the one Propp is really about. Motifs say what a story contains. Functions say how it moves.

## What I measured

**Cleaning.** Lowercase, strip punctuation, split into tokens. Stopwords come out for the word-frequency pass (NLTK's English list) so "the" and "and" do not dominate. Motif matching runs on the tokens themselves, as exact word matches, so "king" and "king," collapse into the same token and "king" does not get counted inside another word.

**Motifs.** Related words are grouped into eight motifs:

| Motif | Words |
|---|---|
| royalty | king, queen, prince, princess, kingdom |
| magic | magic, spell, enchanted, fairy, witch |
| forest | forest, woods |
| animals | wolf, horse, bird, dog, cat |
| family | mother, father, daughter, son, brother, sister |
| journey | road, journey, travel, wander, path |
| death | dead, death, kill, killed |
| gold | gold, treasure, silver |

Each story gets a count per motif, and a binary flag: the motif is either in the story or it is not. That binary flag is a Bernoulli trial. Across 63 stories, the proportion of tales where a motif appears is the p of that distribution.

**Conditional probability.** For every pair of motifs I computed P(A | B), the chance A is present given that B is present. This is the same calculation as a two-way contingency table, just read as a narrative question: if a story is set in a forest, how often are there animals?

**Story fingerprints.** Counts describe the corpus. They hide the shape of a single tale. Each story is also drawn as a radar chart, one axis per motif, so an animal-and-forest tale and a royalty-and-family tale do not look the same. The mean of those profiles is a "typical" Grimm tale. No real story matches it. It is a centre of mass, not a plot.

**Propp functions.** Motifs still do not say what happens in what order. I used a reduced set of Propp's functions and detected them with keywords:

absentation, interdiction, violation, villainy, mediation, departure, receipt of a magical agent, guidance, struggle, victory, return, wedding.

The detector walks the text and records the order those keywords appear. That sequence is the story's structural trace.

**Transitions.** From those sequences I built a matrix of P(next | current): the probability that function B follows function A inside a tale. Read as a graph (NetworkX), nodes are functions and the thicker edges are the transitions the corpus actually prefers. That graph is a small narrative grammar.

**A generator.** The last step samples a path through the transition matrix and, for each function, pulls a real Grimm sentence that the keyword detector had filed under that function. It is not a language model. It is a Markov chain over story events, with the sentences borrowed from the tales that contained them.

## What came out

Mention counts, summed across all tokens in all 63 tales:

| Motif | Mentions | Stories containing it |
|---|---:|---:|
| family | 574 | 45 (71%) |
| royalty | 546 | 29 (46%) |
| animals | 366 | 40 (63%) |
| death | 144 | 41 (65%) |
| gold | 118 | 34 (54%) |
| forest | 89 | 21 (33%) |
| magic | 73 | 19 (30%) |
| journey | 65 | 26 (41%) |

The two columns disagree, which is the useful part. Royalty is talked about a lot, but only inside about half the tales. Death is mentioned far less often, and still shows up in about two thirds of them. Family is both frequent and widespread. Magic, which is what people expect from a fairy tale, is the rarest motif in this keyword set.

A few conditional probabilities, from the binary flags:

- P(family | royalty) = 97%. A tale with a king or a princess almost always has a family relationship in it as well.
- P(animals | forest) = 86%. Forest tales really do come with animals.
- P(gold | royalty) = 72%. Treasure sits next to royalty more often than not.
- P(family | forest) = 90%. The domestic plot is not confined to the palace.

On the structural side, the keyword detector is uneven, and that matters. Guidance (62) and absentation (60) fire constantly. Violation never matched. Interdiction matched 3 times. Struggle matched 8. So the transition matrix is a picture of the functions the keywords could see, not of all 31 of Propp's functions.

Where the detector did fire, the chain is readable:

- After an absentation, the next detected function is villainy about 40% of the time, or mediation about 38%.
- Villainy is followed by mediation about 85% of the time. Someone hears about the problem.
- Mediation is followed by departure about 63% of the time.
- Departure is followed by guidance about 80% of the time.

That is the shape the corpus prefers: someone is gone, a threat is named, the news travels, the hero leaves, help shows up. It is a thin slice of Propp, and it is the slice the keywords could actually catch.

The generator makes the limit obvious. The event order can follow that chain, and the sentences are still stolen from unrelated tales, so the plot falls apart within a few lines. The sample in the notebook starts as a journey, picks up something like magical assistance, and slides into conflict. It sounds like a fairy tale that has been badly remembered. That is about the right level of success for a transition model with no notion of characters.

## How solid is this

The analysis is only as good as the keyword lists. "Son" does not know whether it means a child or a sound. "Bird" counts the same in a farmyard tale and in a transformation. Propp's functions are not keywords. A wedding can happen without the word "wedding", and a violation in these tales is often just someone doing the forbidden thing with no verb like "disobeyed". The empty violation row is a detector failure, not evidence that Grimm characters obey the rules.

Counts and presence answer different questions, and mixing them up would flatten royalty. I kept both.

The transition probabilities on the rare functions are unstable. Receipt of a magical agent only appears 9 times, so a probability of 1.0 out of that row is a handful of stories, not a law.

Nothing here is a classifier and nothing is held out as a test set. It is a descriptive model of one corpus: 63 English Grimm texts, one translation, one set of hand-built lists. A different translation, or Andersen, or a non-European tale tradition, would move the numbers.

## Running it

The notebook is ordered the way the analysis was built: load, clean, motifs, probabilities, conditional pairs, radar charts, Propp sequences, the transition matrix, the network, the generator.

```bash
pip install pandas numpy matplotlib nltk networkx
python -c "import nltk; nltk.download('stopwords')"
jupyter notebook grimms-fairytales.ipynb
```

`grimms_fairytales.csv` needs to sit next to the notebook. The first columns are an index, `Title`, and `Text`.
