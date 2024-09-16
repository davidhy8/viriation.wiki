This project aims to build a model pipeline that identifies and analyzes scientific literature that report new SARS-CoV-2 mutations.  

# Scraping Training Data
To train our downstream models, we need a comprehensive collection of literature reporting on mutations. The Pokay GitHub repository contains a curated dataset of SARS-CoV-2 mutations, along with publications, preprints, and grey literature that mention these mutations. To retrieve these publications, we scraped all literature mentioned in the Pokay repository using the notebook `pokay_processor.ipynb`. This involved making API calls to PubMed and Rxiv, as well as extracting data from both HTML and PDF sources. The scraped data is formatted into BioC JSON format to maintain consistency for downstream processing. 

# Preprocessing Training Data
To refine the BioC JSON files, we applied regex and date filtering to eliminate irrelevant literature. The remaining text was extracted and organized into a pandas DataFrame for downstream analysis. These examples served as positive training data for the models. Negative training examples were obtained by randomly selecting documents from the [LitCovid](https://www.ncbi.nlm.nih.gov/research/coronavirus/) database.

# Fine-tuning BERT model

# Training LightGBM model

# Final model

