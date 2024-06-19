# Query parsing : 
The search expression is evaluated and reconstructed as a tree of appropriate subqueries. Subqueries might include term queries (finding specific individual words in the search expression - for example hotel), phrase queries (finding multi-term phrases specified in quotation marks in the search expression - for example, "free parking"), and prefix queries (finding terms with a specified prefix - for example air*, which would match airway, air-conditioning, and airport).
# Lexical analysis : 
The query terms are analyzed and refined based on linguistic rules. For example, text is converted to lower case and nonessential stopwords (such as "the", "a", "is", and so on) are removed. Then words are converted to their root form (for example, "comfortable" might be simplified to "comfort") and composite words are split into their constituent terms.

# Document retrieval : 
The query terms are matched against the indexed terms, and the set of matching documents is identified.

# Scoring :  
A relevance score is assigned to each result based on a term frequency/inverse document frequency (TF/IDF) calculation.