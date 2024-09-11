We conduct a systematic scraping of papers from PubMed, BioRxiv, and MedRxiv using specified key terms. For SARS-CoV-2, we align our search terms with those used by LitCovid to ensure consistency. This page provides an overview of our scraping process and its implementation.

**PubMed Scraping**: PubMed papers are retrieved through a command-line process using the `esearch` tool. This tool incorporates additional logic to batch search results, allowing us to automatically retrieve an arbitrary number of papers without hitting API limits. The output is an XML file that undergoes further processing to extract relevant information.

**BioRxiv & MedRxiv Scraping**: For BioRxiv and MedRxiv, we utilize the `paperscraper` package. This package first downloads comprehensive paper dumps from each repository. It then manually filters these dumps to identify papers relevant to our key terms. The output is a JSONL file, which is subsequently processed to extract and organize the data.

**Customization and Outputs**: Our program allows users to specify custom start and end dates, tailoring the scraping process to their specific needs. The program generates two output files:
1. A dictionary containing the BioC JSON for all scraped papers.
2. A CSV file with metadata for each paper, including the author, publication date, and title.
