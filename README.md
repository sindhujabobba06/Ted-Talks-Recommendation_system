# Ted-Talks-Recommendation_system
A content-based recommendation system that suggests relevant TED Talks based on free-text user queries using NLP and Machine Learning.
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/1fc2181a-4b73-459b-9b85-62d511a6944d" />
# Libraries
1.python - google colob
2.Pandas & Numpy- data loading and manipulation
3.Matplotlib/wordcloud - visualization
4.nltk-stopword filtering and text cleaning
# Dataset :- 'tedx_dataset.csv'
**Approach:** Preprocesses talk metadata, converts text to numerical vectors with **TF-IDF**, and ranks the closest matches using **cosine similarity**.
**EDA:** Includes yearly talk-count trends and a WordCloud visualization of the most frequent topics.
## Future Improvements
- Upgrade from keyword-based TF-IDF to semantic embeddings (e.g., Sentence Transformers) for better intent matching.
- Wrap the recommender in a simple web UI using Streamlit.

