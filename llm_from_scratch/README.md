## Process of LLM From Scratch


## Research
How a LLM Works:
- [LLM Token and Context Explanations](https://medium.com/thinking-sand/a-guide-to-large-language-models-for-non-techies-2b2ac152ccc8)

---
### Brief Overview
- tokenizer splits the text into tokens
- embedding layer generates an embedding for all tokens
- transformer takes the embedding layers and mixes them to produce better embeddings
- prediction layer generates a list of probabilities for all tokens, and produces the next one

#### Large Language Models:
**Token Generation System**
- upon giving a LLM a portion of text, it will predict the next token or text afterwards (tokens can be numbers, letters, punctuation, or even whitespaces)
    - Ex. The input text is: *How do large language models* `___`
    - The LLM predicts that the next token might be `work` 
    - Then combining the input sentence and the token generated gets the final text of `How do large language models work`
- This system might see basic, but building upon this process is how ChatGPT works as well by generating texts one token at a time
After each token is generated and added to the end of the sentence, the sentence is passed back to the LLM to generate the next token which is added to the end of the sentence, and passed back
- Ex. after the sentence: `How do large language models work` is generated, the entire phrase is given back to the model
    - which might generate `?`
    - then the sentence `How do large language models work?` is once again passed back to the model
- This process is continued until the max number of tokens has been hit, or the predicted token is EOS (end of sequence) a special token that tells the model to stop generating text

**Embedding (Numerical Representations of Data - Text, Images, Audio)**
- since LLMs consists of mathematical functions that usually work with numbers instead of texts, so before applying any functions, we have to convert the texts to numbers first
- Embeddings: are points in high dimensional space to represent text in meaningful ways
    - Ex. representing the words: cat, dog, apple, orange, car, boat using points in 2-D space
    - In order for the LLM to learn from the representation, words should be grouped based on context 
        - (cat, dog, pets) should be grouped
        - (apple, orange, fruit) should be grouped
        - (car, boat, transportation) should be grouped
    - words should be grouped based on how close they are to each other, not based on spelling
        - ex: car and cat have only a single letter difference, but they should be grouped far from each other
- Distributional Hypothesis: Semantic Similarity
    - words are similar if they appear in or are used in similar contexts
    - cats and dogs are semantically similar since they appear in the same concepts when talking about pets that are frequently owned
- each word is represented by vectors
    - embeddings of texts are defined are vectors
    - where if two embeddings are close to each other, then it means that the texts are semantically similar
    - this concept can also be applied to sentences, paragraphs, articles, and any other pieces of texts

---

### Four Components of a Large Language Model
**Tokenizer**
- splits the input text into tokens for the LLM to read
    - Ex: The text `How do large language models work?` would be split into
        - *What*
        - *is* 
        - *a* 
        - *large*
        - *language*
        - *model*
        - *?*
    - splitting into the number of tokens and the total number of characters as well
    - tokenizers do not always split text into word tokens
        - for example: *overfitting* would be split into *over*, *fit*, *ting*
- models are fed batches of training data and process multiple examples at once

**Embedding Layer**
- takes the list of tokens from the tokenizer, and produces a embedding for each token
- with 7 tokens, the embedding layer would produce 7 embeddings
    - with the first one being a vector representing *What*
    - the second vector representing *is*
    - this process continues until the last embedding: *?*
- embeddings are vectors representing points in dimensional space in a meaningful way
    - in this example, with 7 tokens, the embedding layer would contain 7 vectors
    each representing meaning and context for the models to understand

**Transformer**
- core of modern LLMs
- takes the embeddings, and mixes them together for context for the multiple meanings that some words may have depending on the context it is used in
    - Ex. The word `bat`:
    - `The "bat" flew out of the cave`
    - `He hit the ball with his "bat"`
        - when used with caves or flying means the flying animal bat
        - when used with hit or bat, it means the wooden bat used in baseball
    - the `bat` token is used in both sentences, but they have different meanings for each word
- context is introduced using the ***attention mechanism*** that allows other tokens to pay attention to other tokens
- the scores for each sentence are stored in a correlation matrix
    - Ex. the word `bat` pays attention to both flew and cave, given the sentence: *The "bat" flew out of the cave*
    ![alt text](image_assets/image.png)
        - there is a high attention score between bat and flew, as well between bat and cave
        - the transformer *knows* the most relevant tokens for *bat* is `flew` and `cave`
            - it knows that when bat is used in context with cave, that its referring to the type of bat that *flies out of caves*
    - and the word `bat` pays attention to hit and ball, given the sentence: *He hit the ball with his "bat"*
    ![alt text](image_assets/image-1.png)
        - there is a high score between bat and hit, as well between bat and ball
        - the transformer *knows* the most relevant tokens for bat is `hit` and `ball`
            - it knows that when bat is used in context with hit, that its referring to the type of bat that *hits the baseball*
- the transformer decides which attention mechanism to use based on what the context behind the sentence is
    - mixing the bat embedding with **flew and cave** for the first sentence
    - mixing the bat embedding with **hit and ball** for the second sentence
- the embeddings for each sentence would be different even for the same word, since there is now actual meaning to the words based on the context now
    - or `contextualized embeddings` which allow the model to understand the differences between words that have the same spelling but different meanings (homographs)

**Prediction Layer**
- takes all the embeddings that are created by the transformers and creates a list of predictions for the next token
- words that are more likely have a higher probability while words that are less likely have a lower probability depending on the context
    - ex. if the text was `how do large language models`, then *work* would have a high probability, while unrelated tokens like banana or apple would have low probabilities 
- the most straight forward way to choose the next token would be to choose the token with the highest probability
- but since this would result in the same words and phrases being used over and over again
- the way around this is to take samples from the tokens with higher probability
    - this is why the same prompt will result in different results each time
    - this is also why LLMs are called `probabilistic models`
        - when they are given text, they produce tokens with probabilities, with some getting higher, and others getting lower probabilities
- this probabilistic layer is one of the reasons why LLMs have disclaimers about media produced by them
    - there are no additions that stop the model from generating tokens that lead to inaccurate sentences

---

### Training Large Language Models
Companies like xAI, OpenAi, Meta have to spend millions of dollars in order to train their models
- each step of the components of LLMs have mathematical functions that each have billions of parameters
- all the parameters have to be taught (training the model)
- the datasets that are needed in order to train the model are massive, with open source datasets sometimes having 20 million documents with 30 trillion tokens

***Training Process***
- initialize the model with random parameters
- then split the text dataset into tokens (tokenizer)
- go over all the tokens and for each token ask the model for the prediction of the next token (prediction layer)
- then adjust the parameters of the models so that the actual token has a higher probability and other tokens have a lower probability (using the y or actual results/labels --> not too sure on how LLM datasets are split)

After the training is done, models can then be fine-tuned (further training) on specialized datasets that make the models less likely to produce gibberish