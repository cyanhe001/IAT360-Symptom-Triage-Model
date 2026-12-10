# IAT360 Symptom Triage Model

A fine-tuned DistilBERT model that predicts one of five CTAS urgency categories from an English symptom description. 

## Code
- `symptom_triage_base_training (NEW).ipynb`: Main notebook containing baseline training, hyperparameter experiments, and final model evaluation.
- `symptom_triage_base_training.ipynb`: Earlier version.

## Data and Results
[Google Drive: datasets, training files, and results](https://drive.google.com/drive/folders/1c8r0Qx97qeFZsVYK5Q1koejchmr4gB9K)

The group developed 1,100 prompts for training and validation and 120 additional test prompts.

## Annotation Guide
Our annotation guide is provided in `IAT 360 - CTAS guide.pdf`, based on the [Prehospital CTAS Paramedic Guide, Version 2.0 (2016)](https://www.lhsc.on.ca/media/2904/download).

## Final Model
- Model: `distilbert-base-uncased`
- Learning rate: `2e-5`
- Batch size: `16`
- Weight decay: `0.001`
- Warmup ratio: `0.2`
- Test accuracy: `77.50%`
- Test macro-F1: `0.7805`

[Final model and evaluation files](https://drive.google.com/drive/folders/17GfkDwXE4WnRY09Yv8mgiPGaSjKJg6Xn)

## Video and Slides
[Onedrive](https://1sfu-my.sharepoint.com/:f:/r/personal/wha75_sfu_ca/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fwha75%5Fsfu%5Fca%2FDocuments%2FIAT360%5FGroup2%5FFInalProject&share=cgqCwWcvZ3%5F5RqI5av3N7OAREgUD6%2Dczos79bDxntq1PA8K28Q) [Google Drive](https://drive.google.com/drive/folders/1U_JxgAAzjf6kXnuQPcjFITZC7OsWYSeb?usp=drive_link)
