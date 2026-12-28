# ENP Embeddings 

## Inspect models


### **1. Download and compile fastText**

Copy and run these commands in your terminal, one by one:

```bash
cd ~
```

```bash
git clone https://github.com/facebookresearch/fastText.git
```

```bash
cd fastText
```

```bash
make
```

This should create the `fasttext` executable in your `~/fastText` directory.

### **2. Verify that fastText works**

```bash
./fasttext
```

You should see a list of available commands, including `dump`, `skipgram`, `cbow` and `print-word-vectors`.

If `make` fails because developer tools are missing, run:

```bash
xcode-select --install
```

Then retry `make` after the installation finishes.

### **3. Make fastText permanently available in your terminal**

Add the fastText directory to your `PATH`:

```bash
echo 'export PATH="$HOME/fastText:$PATH"' >> ~/.zshrc
```

Reload your terminal configuration:

```bash
source ~/.zshrc
```

Verify:

```bash
which fasttext
```

Expected output:

```plaintext
/Users/username/fastText/fasttext
```

### **4. Inspect your [Shunpao] model**

Return to your original [Shunpao] embedding directory:

```bash
cd -
```

Then run:

```bash
fasttext dump model.bin args
```

### **5. Other useful commands for analysing your model**

Once fastText is installed, you can also use:

| Command                                           | Purpose                                  |
| ------------------------------------------------- | ---------------------------------------- |
| `fasttext dump model.bin args`          | Inspect training parameters              |
| `fasttext dump model.bin dict`          | Inspect vocabulary and word frequencies  |
| `fasttext nn model.bin`                 | Explore nearest neighbours interactively |
| `fasttext analogies model.bin`          | Explore semantic analogies               |
| `fasttext print-word-vectors model.bin` | Retrieve individual word embeddings      |


## Example 

As an example, we inspect the following model: 

```bash
fasttext dump shunpao_100_100.bin args
```

dim 100
ws 5
epoch 5
minCount 100
neg 5
wordNgrams 2
loss ns
model sg
bucket 2000000
minn 3
maxn 6
lrUpdateRate 100
t 0.0001


The results indicate that `shunpao_100_100.bin` is a **100-dimensional fastText word embedding model trained using the Skip-gram architecture with negative sampling**. It incorporates subword information and excludes words occurring fewer than 100 times in the training corpus.

Assuming your Shunpao corpus consists of historical Chinese newspaper texts (申報), several of these parameters have important implications for historical semantic analysis, vocabulary coverage and the representation of Chinese words.

## **1. Explanation of the model parameters**

| Parameter      | Value     | Definition                           | Implications for your model                                                                                                                      |
| -------------- | --------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `dim`          | 100       | Dimensionality of word embeddings    | Each word is represented by a vector of 100 numerical values. A reasonable compromise between semantic richness and computational efficiency.    |
| `ws`           | 5         | Maximum context window size          | The model learns from up to five tokens on either side of a target word, capturing relatively local semantic and syntactic relationships.        |
| `epoch`        | 5         | Number of training epochs            | The model makes five passes through the training corpus.                                                                                         |
| `minCount`     | 100       | Minimum word frequency               | Only words occurring at least 100 times are retained in the explicit vocabulary. This favours frequent and statistically better-supported words. |
| `neg`          | 5         | Number of negative samples           | For each positive training example, five negative samples are drawn to help distinguish relevant from unrelated contexts.                        |
| `wordNgrams`   | 2         | Maximum length of word-level n-grams | Allows word bigrams in applicable training architectures. However, this parameter does not affect standard unsupervised Skip-gram training.      |
| `loss`         | `ns`      | Negative sampling                    | Uses negative sampling as the training objective, rather than calculating probabilities over the entire vocabulary.                              |
| `model`        | `sg`      | Skip-gram architecture               | Learns word representations by predicting surrounding context words from a target word.                                                          |
| `bucket`       | 2,000,000 | Number of hashing buckets            | Provides two million possible hash slots for storing subword representations. Different subwords may share a bucket.                             |
| `minn`         | 3         | Minimum character n-gram length      | Subword representations use sequences of at least three characters, including word-boundary markers.                                             |
| `maxn`         | 6         | Maximum character n-gram length      | Subword representations use sequences of up to six characters, including word-boundary markers.                                                  |
| `lrUpdateRate` | 100       | Learning progress update interval    | Controls how frequently local token counts are reported to global training progress, which influences learning-rate decay.                       |
| `t`            | 0.0001    | Frequent-word subsampling threshold  | Reduces the influence of extremely frequent words by probabilistically discarding their occurrences during training.                             |

## **2. How your model works**

### **Skip-gram architecture (**`model = sg`**)**

Unlike CBOW, which predicts a target word from its surrounding context, Skip-gram predicts surrounding words from the target word.

For example, consider this hypothetical sentence from the Shunpao corpus:

> 清政府派遣留學生赴日本學習政治法律

Assuming the text has been segmented into words, the model could learn the following relationships:

```mermaid
flowchart TD
    T["留學生 (target)"] --> A["清政府"]
    T --> B["派遣"]
    T --> C["赴"]
    T --> D["日本"]
    T --> E["學習"]
    T --> F["政治法律"]
    classDef target fill:#dbeafe,stroke:#2563eb,color:#172554
    class T target
```

*Illustrative Skip-gram architecture: the target word predicts surrounding context words.*

Over millions of training examples, words appearing in similar contexts tend to acquire similar vector representations.

This makes the model particularly useful for studying historical concepts, semantic associations, intellectual networks and changes in word meaning.

## **3. Parameters particularly important for historical Chinese texts**

### **A. Embedding dimensionality (**`dim = 100`**)**

Your model represents each word in a 100-dimensional semantic space.

| Dimensions           | Advantages                                     | Limitations                                              |
| -------------------- | ---------------------------------------------- | -------------------------------------------------------- |
| 50                   | Computationally efficient                      | May capture fewer semantic distinctions                  |
| **100 (your model)** | Good balance between complexity and efficiency | May miss some fine-grained relationships                 |
| 200                  | Potentially richer semantic representations    | Requires more training data and memory                   |
| 300                  | Greater representational capacity              | May produce less stable representations for sparse words |

For historical research, 100 dimensions is a reasonable starting point, especially if you intend to compare embeddings trained on different chronological subsets of the corpus.

Higher dimensionality does not necessarily mean better results.

### **B. Minimum frequency (**`minCount = 100`**)**

This is one of the most consequential parameters for your historical research.

**Illustrative word frequencies — not actual Shunpao corpus statistics**

```text
中國         ████████████████████  50,000  Retained
教育         █████████████████      12,000  Retained
留學生       ██████████████          2,500  Retained
女留學生     █████████                 150  Retained
--------------------------------------------------
留法女學生   ░░░░░░░░                   85  Excluded
留德女學生   ░░░░░░                     20  Excluded
```

*Bar lengths use a logarithmic scale. The vocabulary inclusion threshold is 100 occurrences. Solid bars indicate retained words; shaded bars indicate excluded words.*

The advantage of this threshold is that it reduces noise arising from OCR errors, rare tokens and unreliable statistical associations.

However, it may also exclude historically significant vocabulary, such as personal names, minor institutions, rare political concepts, emerging terminology and specific groups of overseas students.

FastText can still generate vectors for out-of-vocabulary words using subword information, but these words do not have their own directly trained whole-word representations.

### **C. Context window (**`ws = 5`**)**

```mermaid
flowchart LR
    subgraph L["Left context: up to 5 tokens"]
        direction LR
        A["政府"] --- B["選派"] --- C["青年"] --- D["赴"] --- E["日"]
    end
    T["留學"]
    subgraph R["Right context: up to 5 tokens"]
        direction LR
        F["學生"] --- G["學習"] --- H["政治"] --- I["法律"] --- J["經濟"]
    end
    E --- T --- F
    classDef target fill:#dbeafe,stroke:#2563eb,color:#172554
    class T target
```

*Maximum context window around the highlighted target token. The actual training window is dynamically sampled. Tokenization is illustrative.*

| Window size        | General tendency                                     |
| ------------------ | ---------------------------------------------------- |
| 2–3                | Syntactic and grammatical relationships              |
| **5 (your model)** | Balance between syntactic and semantic relationships |
| 10                 | Broader semantic and thematic relationships          |
| 15–20              | More emphasis on topical associations                |

For historical newspaper analysis, a window of five is a reasonable general-purpose setting. A larger window might be worth testing if your primary objective is to reconstruct thematic or discursive associations.

### **D. Character subwords (**`minn = 3`**, **`maxn = 6`**)**

This is arguably the most important fastText-specific parameter for a Chinese-language corpus.

Unlike conventional Word2Vec, fastText represents words using both whole-word vectors and character-level subword vectors.

For example, the word 留學生 is internally represented with boundary markers as `<留學生>`.

```text
Boundary-marked word:   <  留  學  生  >

3-grams                 <  留  學
                           留  學  生
                               學  生  >

4-grams                 <  留  學  生
                           留  學  生  >

5-grams                 <  留  學  生  >

6-grams                 None (word too short)
```

| Subword length | Extracted character n-grams |
| --- | --- |
| 3 | `<留學`, `留學生`, `學生>` |
| 4 | `<留學生`, `留學生>` |
| 5 | `<留學生>` |
| 6 | None |

This mechanism allows related words to share subword information. For example, 留學生 and 留學生會 share the character trigram 留學生.

However, Chinese differs substantially from alphabetic languages. Many meaningful Chinese words consist of only one or two characters, such as:

| Word | Meaning                        | Character length |
| ---- | ------------------------------ | ---------------- |
| 國    | Nation                         | 1                |
| 教育   | Education                      | 2                |
| 留學   | Study abroad                   | 2                |
| 政治   | Politics                       | 2                |
| 革命   | Revolution                     | 2                |
| 留學生  | Overseas student               | 3                |
| 留學生會 | Overseas students' association | 4                |

With `minn = 3`, two-character words can still have subwords containing boundary markers, but their unmarked two-character sequences are not included as character bigrams.

Consequently, your model may not fully exploit the morphological and compositional properties of Chinese vocabulary.

For future Chinese-language models, I would recommend experimentally comparing `minn = 1` or `minn = 2` with your current setting of `minn = 3`.

### **E. Frequent-word subsampling (**`t = 0.0001`**)**

This parameter reduces the influence of extremely frequent tokens, potentially including Chinese grammatical particles such as 之、的、了、而、也.

It is especially useful in a large historical newspaper corpus, where recurring grammatical constructions and formulaic expressions might otherwise dominate training.

However, subsampling operates on frequency rather than linguistic function. It can also reduce occurrences of frequent but historically meaningful terms.

## **4. Overall assessment of your model**

| Evaluation criterion                    | Assessment                                                  |
| --------------------------------------- | ----------------------------------------------------------- |
| Semantic representation                 | Reasonable baseline                                         |
| Computational efficiency                | Good                                                        |
| Historical newspaper analysis           | Suitable in principle                                       |
| Rare historical vocabulary coverage     | Restricted by the high frequency threshold                  |
| Chinese-specific subword representation | Potentially suboptimal                                      |
| Noise reduction                         | Relatively strong                                           |
| Training intensity                      | Modest; five epochs                                         |
| Diachronic semantic analysis            | Potentially suitable with consistent training and alignment |
| Reproducibility                         | Partial — additional training metadata is needed            |

Most of your parameters correspond to standard fastText defaults, with two notable exceptions:

| Parameter    | Standard fastText default | Your model |
| ------------ | ------------------------- | ---------- |
| `minCount`   | 5                         | **100**    |
| `wordNgrams` | 1                         | **2**      |

The filename `shunpao_100_100.bin` therefore most likely refers to:

- First `100`: embedding dimensionality.
- Second `100`: minimum word frequency.

This interpretation is consistent with the extracted parameters, although the original naming convention would need to be confirmed.

## **5. Suggested parameters for future experiments**

If you want to optimise fastText specifically for historical Chinese newspaper analysis, I would test the following configurations.

| Parameter      | Current model | Rare vocabulary experiment | Thematic analysis experiment |
| -------------- | ------------- | -------------------------- | ---------------------------- |
| `dim`          | 100           | 100                        | 100                          |
| `ws`           | 5             | 5                          | 10                           |
| `epoch`        | 5             | 10                         | 10                           |
| `minCount`     | 100           | 20                         | 50                           |
| `neg`          | 5             | 5                          | 5                            |
| `wordNgrams`   | 2             | 1                          | 1                            |
| `loss`         | ns            | ns                         | ns                           |
| `model`        | sg            | sg                         | sg                           |
| `bucket`       | 2,000,000     | 2,000,000                  | 2,000,000                    |
| `minn`         | 3             | 2                          | 2                            |
| `maxn`         | 6             | 4                          | 4                            |
| `lrUpdateRate` | 100           | 100                        | 100                          |
| `t`            | 0.0001        | 0.0001                     | 0.0001                       |

These are proposed experimental configurations, not proven optimal settings. Ideally, you should also vary one parameter at a time to isolate its impact on semantic quality.

## **6. Academic description of your model**

You could use the following paragraph in the methodological section of a research paper:

Word embeddings were generated using the fastText Skip-gram architecture with negative sampling. The model was trained on the Shunpao corpus using 100-dimensional vectors, a maximum context window of five tokens, and five training epochs. A minimum frequency threshold of 100 occurrences was applied to construct the vocabulary, reducing the influence of infrequent and potentially noisy tokens. Five negative samples were used per positive training example. Character-level subword representations were constructed using n-grams ranging from three to six characters, with a hashing space of two million buckets. Frequent-word subsampling was applied with a threshold of 0.0001. This configuration enables the investigation of semantic relationships and contextual associations within the historical newspaper corpus.

## **7. Further investigation of your existing model**

The extracted parameters describe the model configuration, but they do not establish its actual semantic quality.

I would recommend investigating the vocabulary next:

```bash
fasttext dump shunpao_100_100.bin dict | head -20
```

To export the complete vocabulary and word frequencies:

```bash
fasttext dump shunpao_100_100.bin dict > shunpao_vocabulary.txt
```

To explore semantic associations:

```bash
fasttext nn shunpao_100_100.bin 20
```

Then enter Chinese keywords such as 留學、留學生、教育、文明、革命、日本 or 女學.

You should also recover the original training metadata if available, particularly the corpus size, chronological coverage, Chinese word segmentation method, OCR cleaning procedures, initial learning rate and training thread count. These cannot all be recovered from the `args` output.

**My main conclusion:** your existing model provides a reasonable baseline for historical semantic analysis of the Shunpao corpus. The two parameters I would investigate most closely are `minCount = 100` and `minn = 3`, because they directly affect the representation of rare historical terminology and the linguistic characteristics of Chinese vocabulary.