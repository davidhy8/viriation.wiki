**Goal**:

The primary goal of this system is to streamline the process of identifying papers that introduce new viral mutations. By focusing on papers with mutation-specific content, we can stay current with the evolving landscape of viral genomes, ensuring that our analyses and research reflect the most up-to-date information.

The flagging system in our Viriation project is designed to identify scientific papers that introduce new viral mutations. This allows us to stay on top of rapid changes in the virus genome and ensures that the latest mutation data is captured and processed.

**Process Overview:**
1. Chunking the Full-Text Paper: Each full-text scientific paper is divided into smaller segments, or chunks, of 512 tokens. To preserve context, there is a 1-sentence overlap between consecutive chunks. This segmentation is necessary because BERT-based models like PubMedBERT have a token limit and cannot process an entire paper in one go.

2. Classifying Each Chunk Using Fine-Tuned PubMedBERT: After chunking the paper, each individual chunk is classified using a fine-tuned version of PubMedBERT. The model is specifically trained to identify whether a given chunk discusses new viral mutations. PubMedBERT's biomedical specialization helps in capturing even subtle mentions of mutations within the text.

3. Combining Classifications for Overall Paper Prediction: Once all chunks have been classified, the results are combined to provide an overall prediction for the paper. A LightGBM model, trained using gradient boosting, aggregates the chunk-level predictions to determine whether the paper as a whole is relevant (i.e., whether it introduces new mutations).