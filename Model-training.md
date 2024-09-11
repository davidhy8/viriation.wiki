In the Viriation project, our model training process was conducted in two key steps to ensure accurate classification of scientific literature discussing viral mutations. A significant challenge we encountered was the token size limitation of BERT architectures, which restricts the model’s ability to process full-text documents. To address this, we segmented the papers into smaller chunks and performed classification on each chunk before combining the results for an overall prediction.

Hence, our training process involved two parts:
1. **Fine-Tuning PubMedBERT for Binary Classification:**

We fine-tune the PubMedBERT model to perform binary classification on 512-token chunks that specifically focus on viral mutations within scientific papers. This process uses a dataset called Pokay, which was previously managed and regularly updated by our lab. PubMedBERT, pre-trained on biomedical literature, is particularly well-suited for this task, allowing us to enhance its performance for mutation-specific detection. Each chunk is independently classified, which helps overcome the limitations posed by BERT's token constraint while maintaining a high level of accuracy in identifying relevant content.

2. **Training a Gradient Boosting Model for Paper-Level Classification:**

After chunk-level classification, we use a gradient boosting model with LightGBM to aggregate the results and provide an overall classification of each paper. This model is trained on manually labeled data, where each paper is annotated based on its discussion of viral mutations. By combining predictions from all the chunks, the model delivers a comprehensive assessment, ensuring that even scattered mentions of mutations are captured in the final classification. This two-step process enables us to classify scientific literature more effectively despite the inherent token size constraints of BERT-based models.








