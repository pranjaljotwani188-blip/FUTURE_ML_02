** Support Ticket Classification System

**Internship:** Future Interns — Machine Learning Track
**Task:** 2 of 3

 Objective
Build an NLP-powered system to automatically classify customer support tickets into categories and assign priority levels, helping support teams respond faster and smarter.

 Tools & Technologies
- Python
- NLTK (Natural Language Toolkit)
- Scikit-learn (Logistic Regression, Naive Bayes, Random Forest, Gradient Boosting)
- TF-IDF Vectorization
- Pandas, NumPy
- Matplotlib, Seaborn
- Jupyter Notebook

 Approach
1. Dataset Creation — Generated 504 realistic support tickets across 5 categories
2. Text Preprocessing — Lowercase → remove punctuation/numbers → remove stopwords → stemming
3. Feature Extraction — TF-IDF vectorization with unigrams and bigrams
4. Model Training — Trained and compared 4 classification models
5. Priority Tagging — Rule-based + ML system for High/Medium/Low priority
6. Live Demo — classify_ticket() function for real-time classification
7. Dashboard — Business-ready visualization with SLA guidelines

 Results
- **Best Model:** Logistic Regression
- **Overall Accuracy:** 100%
- **F1-Score:** 100%
- **Total Tickets Classified:** 504

 Priority SLA Guidelines
- 🔴 High Priority → Respond within 2 hours
- 🟡 Medium Priority → Respond within 24 hours
- 🟢 Low Priority → Respond within 72 hours

Track
Machine Learning | Future Interns
