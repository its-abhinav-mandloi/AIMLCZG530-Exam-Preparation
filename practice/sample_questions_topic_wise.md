# NLP Sample Questions Topic Wise

Collected primarily from `NLP_Practice_Set (1).pdf`.

## Introduction And Applications
Source: `NLP_Practice_Set (1).pdf`

1. Consider the sentence: `"I made her duck."` Identify two different types of ambiguity present in this sentence.
2. Explain the interpretations associated with each type of ambiguity.
3. Given the raw text `"Ph.D. students aren't going to the AI-Conference!!"`, perform tokenization, stop-word removal, and lemmatization, showing the output after each step.
4. Identify the level of linguistic analysis where the failure occurs in each of the following:
5. `"Large have green ideas nose."`
6. `"Colorless green ideas sleep furiously."`
7. `"Can you pass the salt?"` when it is interpreted literally instead of as a request.
8. Given `TP = 80`, `FP = 20`, `FN = 10`, and `TN = 90`, calculate Precision, Recall, and Accuracy.

## Language Models
Source: `NLP_Practice_Set (1).pdf`

1. Given a corpus of three sentences, calculate the Maximum Likelihood Estimation probability for the bigram `P(b|a)`.
2. Using the same corpus, calculate `P(b|a)` using Add-1 smoothing.
3. A language model assigns probabilities `P(w1) = 0.5`, `P(w2|w1) = 0.2`, and `P(w3|w1,w2) = 0.1`. Calculate the perplexity of the sentence.
4. Calculate the interpolated trigram probability using `lambda1 = 0.5`, `lambda2 = 0.3`, and `lambda3 = 0.2`.

## Neural Language Models And Intro To LLMs
Source: `NLP_Practice_Set (1).pdf`

1. If the vocabulary size is `5000` and embedding dimension is `100`, what is the size of the embedding matrix?
2. If the context window considers 3 previous words, what is the dimension of the concatenated input vector fed into the hidden layer?
3. For an input `z = 0`, calculate the sigmoid output and tanh output.
4. Given logits `[2.0, 1.0, 0.1]`, calculate the softmax probability for Word A.
5. Calculate the total number of trainable parameters in a feedforward neural language model for the given vocabulary size, embedding dimension, context window, and hidden layer size.
6. If the actual next word is `"apple"` and the predicted distribution is `[0.1, 0.6, 0.3]`, calculate the cross-entropy loss.
7. Why can a single-layer perceptron not solve the XOR problem?
8. How does adding a hidden layer with non-linear activation functions solve the XOR problem?
9. Distinguish between pre-training and fine-tuning in the context of LLMs.
10. In prompt engineering, what is the difference between zero-shot and few-shot inference? Give a brief few-shot example.

## Vector Semantics
Source: `NLP_Practice_Set (1).pdf`

1. In a corpus of `100` documents, the word `"neural"` appears in `10` documents and appears `5` times in document `D1`. Calculate the TF-IDF weight for `"neural"` in `D1`.
2. Given vectors `A = [1, 2, 0]` and `B = [0, 3, 4]`, calculate the cosine similarity.
3. A document contains the words `"Apple"` and `"Red"` with embeddings `[0.5, 0.5]` and `[0.1, 0.9]`. Calculate the centroid document vector.
4. Calculate the Euclidean distance between vectors `[1, 5]` and `[4, 1]`.

## Word Embeddings
Source: `NLP_Practice_Set (1).pdf`

1. In a Skip-gram model with window size `2`, given the sentence `"The quick brown fox jumps"` and target word `"brown"`, identify the input word and the target context words.
2. In a Skip-gram model with negative sampling, calculate the updated input vector for the given target, context, probability, and learning rate.
3. Using the parallelogram analogy model, how would you calculate the vector for `"King"` given vectors for `"Queen"`, `"Man"`, and `"Woman"`?
4. Compare LSA and Word2Vec on sparsity of vectors and interpretability of dimensions.

## POS Tagging With HMM
Source: `NLP_Practice_Set (1).pdf`

1. In a tagged corpus where `DT` appears `100` times and is followed by `NN` `60` times and `JJ` `30` times, calculate `P(NN|DT)` and `P(JJ|DT)`.
2. Disambiguate the word `"book"` in the sequence `"read book"` using the given transition and emission probabilities.
3. In HMM POS tagging, what are the hidden states?
4. In HMM POS tagging, what are the observations?
5. Which algorithm is used to find the most probable sequence of hidden states in an HMM, and what is its time complexity with respect to the number of states `N`?

## Statistical, ML, And Neural POS Models
Source: `NLP_Practice_Set (1).pdf`

1. Calculate the Viterbi path probability for the first word in the sentence `"Time flies"` using the given start and emission probabilities.
2. Given Viterbi values and backpointers at the end of a sentence of length `3`, determine the best tag sequence.
3. Why is MEMM generally considered more flexible than a standard HMM for POS tagging?
4. In a simple RNN-based POS tagger, what is the dimension of the output layer at each time step, and which activation function is applied to obtain tag probabilities?
