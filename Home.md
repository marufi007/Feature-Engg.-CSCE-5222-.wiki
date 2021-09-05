Welcome to the Feature-Engg.-CSCE-5222- wiki!

I am Md Marufi Rahman. I collaborated with Thasina Tabashum, my team mate.
1)
Data Creation file: we have scraped 6 sites articles about Self driving cars and labeled them as Good and Bad Reviews

2)Exploration of Data: Some Data analyses are done in this notebook. For example, the frequency of each label and the frequencies of words in the articles

3)Feature Engineering: In this file, we did some text cleaning, and preparation such as removing punctuation, converting all to lowercase. Furthermore, did some feature selection process using tfidf.

4)Model Training: we only applied KNN and SVM, because of the small dataset. And also because the majority of the labels were from negative reviews, the models are predicting as negative. That's why no accuracy in the test set. That means the model is overfitting.