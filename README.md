# The Hidden Mathematics of Storytelling

I've always been interested in folklore and mythology. Many stories, even from very different cultures, seem to follow similar patterns in how they unfold.

One explanation for this comes from the folklorist Vladimir Propp, who proposed that fairy tales are built from recurring narrative functions such as a villain appearing, a hero leaving home, receiving help, facing trials, and eventually returning or being rewarded.

This made me wonder whether storytelling might have an underlying structure that can be explored computationally.

I decided to analyse the Grimm Brothers’ fairy tales as a dataset, looking for patterns in the motifs and narrative events that appear across stories.

**Notebook:** [grimms-fairytales.ipynb](grimms-fairytales.ipynb)
**Dataset:** [grimms_fairytales.csv](grimms_fairytales.csv) (source: Kaggle)

## Preparing the Dataset

Before doing any analysis, I first explored the dataset and did some basic preprocessing.

The dataset contains the title and full text of each story. I started by checking the structure of the dataset and removing an unnecessary index column that came with the CSV file.

I also calculated the text length of each story, mainly to get a rough sense of the size of the dataset.

## Cleaning the Text

Before analysing the language in the stories, the text needed some cleaning.

Right now words like:

King

king

king,

would all be treated as different words, even though they refer to the same thing.

To avoid this, I did two preprocessing steps:

- converting all text to lowercase

- removing punctuation and special characters

I also removed stopwords (common filler words such as the, and, is) using the NLTK stopword list so the analysis focuses more on meaningful words.

## Trial 1: Detecting Narrative Motifs

Looking only at individual words is not very useful for understanding storytelling structure. Instead, I grouped related words into broader narrative motifs.

For example:

king, queen, prince, princess → royalty

witch, spell, enchanted → magic

wolf, horse, bird → animals

This allows the stories to be analysed in terms of recurring narrative elements, rather than just vocabulary.

For each story I counted how many times words related to each motif appear.

This gave a rough measure of how strongly each motif appears within the story.

## Trial 2: Motif Probabilities

Once the motifs were detected, I looked at how often each motif appears across the dataset.

The chart below shows the distribution of narrative motifs in the Grimm fairy tales.

Motifs such as family relationships and royalty appear very frequently, which suggests that many of the stories revolve around domestic conflict, inheritance, and social hierarchies.

Each motif can be treated as a Bernoulli random variable, either it appears in a story or it does not. The bar chart above shows the probability of each motif appearing, equivalent to the p parameter in a Bernoulli distribution.

## Trial 3: Conditional Probability Between Motifs

I applied the same idea to narrative elements in fairy tales.

For example:

What is the probability that gold appears given that a story contains royalty?

What is the probability that animals appear given that a story takes place in a forest?

This can be written mathematically as:

P(A | B)

Instead of selecting just a few examples, I computed the conditional probability for every pair of motifs.

Some relationships were quite intuitive:

forests often imply animals

royalty frequently appears alongside treasure or gold

## Trial 4: Narrative Fingerprints of Stories

While motif counts show how frequently elements appear across the dataset, they don't show the structure of individual stories.

To visualize this, I represented each story as a radar chart, where each axis corresponds to a motif.

This produces a kind of narrative fingerprint for each story.

Some stories have strong animal and forest themes, while others are dominated by royalty or family dynamics.

### The Average Grimm Fairy Tale

Out of curiosity, I also computed the average motif profile across all stories.

This produces a kind of "typical Grimm fairy tale".

Of course no individual story perfectly matches this shape, but it gives a sense of the overall narrative world of the dataset.

## Trial 5: Detecting Narrative Functions (Propp)

Motifs describe what appears in stories, but they don’t fully capture how stories unfold.

To explore narrative structure further, I looked at "Propp’s narrative functions".

Propp identified 31 recurring narrative events that appear across fairy tales, such as villainy, departure, struggle, victory and return. These events describe the structural progression of a story rather than just its themes.

Detecting all of these functions automatically from raw text is quite difficult, so I created a simplified version using keywords commonly found in the Grimm stories.

Using these keywords, I attempted to detect which narrative functions appear within each story and in what order.

## Trial 6: Narrative Transition Probabilities

Once the narrative functions were detected, I wanted to see whether certain events tend to follow others.

If fairy tales follow recurring structural patterns, some narrative events should increase the likelihood of other events occurring afterwards.

To explore this, I computed a **transition matrix** that measures the probability that one narrative function follows another within the stories.

The transition matrix is built using conditional probabilities of the form:

P(B | A)

which represents the probability that event **B** occurs given that event **A** occurred previously.

This allowed me to model the stories as a kind of **probabilistic narrative structure**, where certain events naturally lead into others.

This suggests that fairy tales follow a kind of probabilistic narrative structure, where certain events tend to lead to others.

## Trial 7: Narrative Grammar as a Network

Reading the transition matrix directly was quite difficult, so I tried visualising it as a network graph using the NetworkX library.

In this graph:

nodes represent narrative functions

arrows represent transitions between events

thicker edges indicate stronger probabilities

This made it easier to see how stories tend to move between events.

## Trial 8: Generating Story Sequences

Finally, I used the transition probabilities to generate new story structures.

The generator begins with a starting event and samples the next event using the probabilities observed in the Grimm dataset.

For each narrative function it selects a sentence from the corresponding pool of Grimm story sentences.

At first glance the output might feel a bit like a random story generator, but technically it isn’t completely random. The sequence of events is guided by the transition probabilities learned from the Grimm stories, meaning each step in the narrative is influenced by the statistical structure of the dataset. So while the results can be a little chaotic, they are still loosely grounded in the underlying narrative patterns of the original tales.

The result is a probabilistic remix of the original stories. The story sounds a little insane, but still strangely fairy-tale-like.

Part of the reason it feels chaotic is because the sentences come from completely different Grimm stories, so the narrative continuity breaks quite quickly. However, the underlying structure still loosely follows some of the patterns discovered earlier in the analysis. The sequence begins with a journey, moves into magical assistance, and eventually leads into conflict, which mirrors some of the transitions that appeared frequently in the transition matrix.

So while the story might feel like a random generator at first glance, the sequence of narrative events is actually guided by the probabilistic relationships between story functions learned from the dataset.

I had a little too much fun with this part to be honest.

## Reflection

This project started with a simple curiosity about whether fairy tales might follow hidden structural patterns, but while working with the dataset it quickly became clear that the possibilities for analysis are almost endless. Storytelling has been studied for centuries, and there are already many theories about narrative structure, from Vladimir Propp’s functions to Joseph Campbell’s Hero’s Journey, and even Kurt Vonnegut’s famously rejected thesis on story shapes...none of which I used directly, but all of which point to how long people have sensed there is structure here worth finding.

Exploring the Grimm fairy tales through data made me realise how many different directions this kind of analysis could take. There are countless narrative patterns, themes and structures that could be uncovered depending on the approach.

It was also a really satisfying experience working through the dataset and building the analysis step by step on my own. Even though the models here are quite simplified, they show how storytelling structures can be explored computationally.

If I continue this project further, I would definitely like to turn it into a data visualisation project, possibly combined with a story archetype generator that allows different narrative structures to be explored interactively.
