# Krishna Keshav

**IIT Kharagpur · B.Tech. (Hons.) in Mining Engineering · Class of 2029**

[Email](mailto:krishnak25@kgpian.iitkgp.ac.in) · [LinkedIn](https://www.linkedin.com/in/krishna-keshav-53b654372/) · [Repositories](https://github.com/124-CE?tab=repositories)

I work on machine learning problems where a prediction guides a decision. My recent projects ask which community to recommend next and when a team should spend money locating a customer. I like comparing simple baselines with more complex models and investigating where they fail.

## Featured projects

### [Which Sphere should I join next?](https://github.com/124-CE/124-CE/tree/main/Dahype)

**Recommendation systems · Offline evaluation · Diversity and cold start**

I built a community recommender for the Dahype AI/ML application task, using 100,836 MovieLens ratings as a proxy for membership. I compared popularity, item similarity, genre profiles, implicit ALS, BPR, EASE and weighted hybrids.

- EASE with diversity reranking reached **0.07970 NDCG@10** on held-out interactions, up from **0.04501** for popularity.
- A paired bootstrap showed uncertainty in the hybrid’s small validation lead. An audit revealed why new items missed the final list. None reached the top 100 candidates.

[Research questions and results](https://github.com/124-CE/124-CE/tree/main/Dahype#research-questions-and-decisions) · [Run in Colab](https://colab.research.google.com/github/124-CE/124-CE/blob/main/Dahype/Dahype_Sphere_Recommendations.ipynb)

### [When is skip tracing worth the cost?](https://github.com/124-CE/CreditNirvana-ps2-rpc-skiptrace)

**Open IIT Data Analytics 2026 · Top 10 finalist · Team Data401**

We analysed roughly 51,000 call records. Our continuous-time Hidden Markov Model accounted for ageing evidence, and we combined its estimates with gradient boosting and isotonic calibration. A value-of-information policy determined when to spend on skip tracing.

In our team's held-out evaluation, the hit rate rose from **25.1% to 46.3%** while expenditure fell from **₹25.3k to ₹5.6k**.

## More projects

| Project | What I worked on |
|---|---|
| [Next-word prediction](https://github.com/124-CE/lstm-next-word-predictor) · [Live demo](https://lstm-next-word-predictor-hwz5hz2vjhvvmskipvkqjm.streamlit.app/) | Trained a word-level LSTM on a sample of the Cornell Movie-Dialogs Corpus and deployed an interactive top-five predictor with Streamlit. |
| [Aerial Robotics Kharagpur perception task](https://github.com/124-CE/ARK-Selection-task-perception-team-2025-26) | Combined denoising, background subtraction and Sobel gradients with a Hough transform implemented from scratch to track a moving tool’s centreline. |
| Fixed-wing UAV · Kshitij, IIT Kharagpur | Worked in a four-person team on aerodynamic calculations, weight optimisation, electronics integration and flight testing. |

## Tools and interests

- **Programming** · Python, C++, C, SQL fundamentals
- **Modelling** · NumPy, pandas, SciPy, scikit-learn, TensorFlow/Keras, OpenCV
- **Development** · Git, Jupyter, Matplotlib, Streamlit, Gradio
- **Currently exploring** · Probabilistic modelling, multilingual NLP and transformer-based text classification

## Recognition

- Top 10 finalist, Open IIT Data Analytics Competition 2026
- All India Rank 9257, JEE Advanced 2025
- Top 1% at exam-centre level, National Standard Examination in Physics 2025

I'm open to internships and research collaborations in applied machine learning.
