This project aims to build a model pipeline that identifies and analyzes scientific literature that report new SARS-CoV-2 mutations.  

# Scraping Training Data
To train our downstream models, we need a comprehensive collection of literature reporting on mutations. The Pokay GitHub repository contains a curated dataset of SARS-CoV-2 mutations, along with publications, preprints, and grey literature that mention these mutations. To retrieve these publications, we scraped all literature mentioned in the Pokay repository using the notebook `notebook/pokay_processor.ipynb`. This involved making API calls to PubMed and Rxiv, as well as extracting data from both HTML and PDF sources. The scraped data is formatted into BioC JSON format to maintain consistency for downstream processing. 

# Preprocessing Training Data
To refine the BioC JSON files, we applied regex and date filtering to eliminate irrelevant literature. The remaining text was extracted and organized into a pandas DataFrame for downstream analysis. These examples served as positive training data for the models. Negative training examples were obtained by randomly selecting documents from the [LitCovid](https://www.ncbi.nlm.nih.gov/research/coronavirus/) database. These tasks were performed in `notebook/full_preprocessing.ipynb` 

Our pipeline utilized two different models for text chunk classification and overall paper classification, as BERT models have an inherent token size limitation. As a result, we had to prepare separate training datasets for each task. For chunk-level classification, each document was split into 512-token chunks with a one-sentence overlap. These chunks were manually annotated using the `sentence_labelled.ipynb` tool. The annotated chunks were then combined into a DataFrame, which included the 512-token text chunk, the original paper ID, the chunk label, and the overall paper label. This dataset was later used to train the LightGBM model.

# Fine-tuning BERT model
To fine-tune the BERT model we performed two rounds of fine-tuning. 

1. In the initial phase, we evaluated the performance of three pre-trained models—PubMedBERT, COVIDTwitterBERT, and BioBERT—by applying transfer learning for sequence classification. We used a training dataset consisting of approximately 500 papers. At this stage, we applied truncation at the token-size limit, as the truncated sections often included the abstract or introduction, which are typically sufficient for classifying many papers. Among the models, PubMedBERT demonstrated the highest performance with a recall rate of 93.9%. Based on these results, we selected PubMedBERT for further fine-tuning in subsequent stages.

2. After selecting PubMedBERT, we conducted a second round of fine-tuning using approximately 100 annotated text chunks, each consisting of 512 tokens. These chunks were selected to refine the model’s understanding of more granular information. Following this additional fine-tuning, the model’s recall rate improved to 95.6%, surpassing our established performance threshold.

# Training LightGBM model


# Final model

