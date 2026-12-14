# Clinical_nlp_assistant
Clinical NLP & Evidence-Based Medical Assistant

An end-to-end Natural Language Processing (NLP) portfolio project exploring clinical text classification, biomedical entity extraction, patient-friendly summarisation, and Retrieval-Augmented Generation (RAG) using real-world medical transcription data.

Project Architecture & Progression

This repository is structured into four sequential, self-contained notebooks documenting the evolution from classical machine learning to modern domain-specific LLMs:

Milestone	Notebook	Core NLP Task	Models & Tools	Key Findings
Step 1
	01_medical_specialty_classifier.ipynb	Multi-class text classification & error analysis	TF-IDF, Logistic Regression, scikit-learn, NLTK	Achieved 58.6% accuracy (0.61 macro F1) across 8 specialties after deduplicating 532 cross-posted records; confusion matrix revealed anatomical overlap between Surgery and organ specialties.
Step 2
	02_biomedical_ner_search.ipynb	Biomedical Named Entity Recognition (NER) & semantic search	d4data/biomedical-ner-all, NeuML/pubmedbert-base-embeddings	Extracted structured diseases, procedures, and medications with subword aggregation; built a 768-dim semantic search engine matching layperson queries ("heart attack") to clinical jargon ("myocardial infarction").
Step 3
	03_patient_friendly_summariser.ipynb	Abstractive medical summarisation & readability testing	google/flan-t5-base, textstat	Quantified the limitations of small seq2seq models (250M params) on noisy clinical headers (246 -> 9 words, Flesch-Kincaid Grade 10.9 -> 13.6), motivating larger instruction-tuned LLMs.
Step 4
	04_evidence_based_rag_bot.ipynb	Grounded clinical Q&A with hallucination guardrails	FAISS, PubMedBERT, Qwen/Qwen2.5-3B-Instruct	Indexed 3,967 unique clinical records in FAISS; translated complex diagnostics into plain English and verified strict refusal on out-of-scope queries.


Tech Stack

• Data & Evaluation: Python, Pandas, NumPy, Hugging Face datasets, scikit-learn, textstat, Seaborn
• Transformers & Embeddings: PyTorch, Hugging Face Transformers, Sentence-Transformers (PubMedBERT), Qwen2.5-3B-Instruct, FLAN-T5
• Vector Retrieval: FAISS (IndexFlatIP cosine similarity)

My Disclaimer

I built this project strictly for educational and NLP research purposes using public transcription data (galileo-ai/medical_transcription_40). It is not intended for clinical diagnosis or medical decision-making.
