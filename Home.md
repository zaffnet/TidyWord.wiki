# Welcome to Tidy Word

This wiki is the basic introduction to the working of TidyWord, our future hopes with the project and how to make this project as fun and interesting as possible.

### Introduction
> We started this project as a tool in C to find various similarity measures of large documents as a part of our college assignment. We were more interested in experimenting how to find whether two documents are similar as accurately as possible. This led us to first write a piece of code that efficiently cleans large files. We called it **TidyWord** and we retained this as the name of the Project. (**In the beginning was the Word, and the Word was with God, and the Word was God. John 1:1**). Later we added the Porter's Stemmer in ANSI C and wrote another code that finds the similarity measures.

### Experiment
1. As is the case with many news articles and texts, words that are not present in dictionaries like proper nouns (names of persons, places, etc), abbreviations (like UNESCO, UNO, NASA etc) and numbers (like dates) are more important in defining the document. They are the representative words of the document. In fact, who, when, where, whom, how, etc. are the basic questions asked in journalism as well as in other fields. We tried to give more weight to these terms in the document.  
2. It is obvious that words in a text differ in length. Short words occur more frequently than long words. In fact, the average word length in English is [approximately 4.8](http://norvig.com/mayzner.html) and this means that to even out the probabilities of words, we have to multiply them by a coefficient that takes care of the word length. In other words, we tried to give more weight to long words as compared to short words. It is noticeable that long words generally help in defining and categorizing the document (a document under the category "psychology" will contain words like psychosomatic, psychotherapeutic, etc.)

### Challenges
1. To write an efficient code which will be able to quickly process very large documents.
2. To increase the accuracy of word similarity measure. This was important because the code would be used by our clustering algorithm to put the documents under various categories.

### Implementation
**Input:** Two raw documents whose similarity is to be measured  
**Output:** A single number that will indicate how similar the documents are. The number might range from 0 to 1 where 0 means very dissimilar and 1 means very similar. The threshold is close to 0.5  
**Objective:** To find this number as exactly as possible.  

1.  We first accepted the input files and lists of stop and base words. Stop words are the most common words in a language (e.g., this, is, the, etc) that can be easily dropped without any effect. They are roughly around 600. Base words form a collection that is found in almost all dictionaries. Their list contains nouns, verbs and adjectives that are in their base forms (like play, rather than played, plays, playing, etc. and large instead of larger and largest). The base words list has about 20,000 - 25,000 terms.
2. We dropped punctuations and special characters and then compared each word with the stop words. To implement this we used a Retrieval Tree (also called a trie) to store the stop words. The use of trie allowed us to compare for a stop word in nearly constant time.
3. We then compared each word with the base words. Again we used a trie to store base words. Now three cases are possible: 
  3. 1. the word is present in the trie: in this case nothing much is to be done. 
  3. 2. the word is at least 75% similar to a base word: in this case we replaced the original word by the corresponding base word. 
  3. 3. the word is very dissimilar to any word present in the trie: we assumed that the word is a proper noun and gave more weight to it.  

The idea was to concentrate the word cloud to as small a volume as possible. Reducing words to their base forms also helped in achieving the goal of Stemming more quickly and efficiently.  
4. The tidied output files were then passed through the [Porter's Stemmer](https://en.wikipedia.org/wiki/Stemming) to reduce inflected words to their stems. 
5. We then made the word cloud using a trie. We formed the document vector by traversing the trie using Depth First Search. We calculated Euclidean distance, Cosine Similarity, Jaccard's Similarity and Pearson Correlation Coefficient all at once.

### More To Do
We are now trying to add averaged Kullback-Leibler divergence measure. Our goal remains the same: enhance the code to increase its efficacy it determining document similarity. Also, we are trying to ascertain whether our assumptions have any effect in increasing the accuracy of the code.

### Contributions
We need ideas and suggestion on how to improve the code. Positive criticism is welcome. You can contribute to this project and add codes for various Information Retrieval processing like document classification, clustering, anomaly detection, etc. 












