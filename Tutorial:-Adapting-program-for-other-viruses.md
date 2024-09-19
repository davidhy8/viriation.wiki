This page will serve as a tutorial demonstrating how you can adapt the viriation program for any virus of choice. This will mostly involve fine-tuning the BERT and gradient boosting models for your specific purpose.

# Installation
Follow steps 1, 2, 3, and 5 of the [installation guide](https://github.com/davidhy8/viriation/wiki/Installation-Guide) to setup the program. 

# Modify models
The current PubMedBERT model was trained to recognize literature that report SARS-CoV-2 mutations. Therefore, papers reporting mutations from other viruses will not be flagged. In order to adapt the BERT model to recognize your virus of interest, it is recommended that you follow the similar procedure that we implemented to train our PubMedBERT model in `notebook/train.ipynb`. This procedure is detailed [here](https://github.com/davidhy8/viriation/wiki/Model-Training-for-COVID%E2%80%9019).

## Fine-tune BERT model
As a database of mutations may not be available for your virus of interest, in some cases, users will need to manually prepare data to train their BERT model. In our study with SARS-CoV-2, we included 300 positive examples and 300 negative examples of literature (publications, preprints, grey literature) reporting mutations for SARS-CoV-2. It is recommended that roughly the same is prepared for your virus of interest if possible. In cases where very few literature are available for the virus of interest, it may be beneficial to use the model we trained for SARS-CoV-2 as the base model, and fine-tune it using the few literature that you can find.

The second step of training the BERT model would involve fine-tuning the model with annotated text chunks of 512 token size. This process is made easy with the notebook `notebook/dataset_labeller.ipynb` which reads in a dataframe of consisting of the columns DOI, and text (full-text document) and divides the document into text chunks so the user can label it in the command line. In the SARS-CoV-2 study, roughly 100 annotated text chunks. 

## Fine-tune gradient boosting model
This gradient boosting model was originally trained to evaluate the positional importance of each text chunk classification in the paper when making an overall prediction of the papers relevance. Since positional information within literature (e.g. abstracts, conclusions) does not generally change, it is optional whether you choose to fine-tune the gradient boosting model or not. If you decide to do so, please view `notebook/train.ipynb` and `notebook/lightGBM_train.ipynb` which outlines this process. Note that more than 10000 text chunks from 600 papers were used originally to train this model.

# Refactor program for virus
## Literature scraping
The web-scraping program was previously designed to capture new SARS-CoV-2 literature. In order to capture papers discussing your virus of interest, you will need to modify the search terms used in `run.sh` and `app/scripts/scrape_papers.py`. 

## Annotation options