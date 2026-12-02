# AraInsights — Intelligent Arabic Review Analytics for Business Insights

> **Capstone Project for Samsung Innovation Campus × Misk Foundation**  
> **Samsung Innovation Campus – AI Program**

AraInsights is an AI-powered platform that analyzes Arabic customer reviews to help businesses understand customer sentiment and turn feedback into actionable insights. It combines a fine-tuned Arabic sentiment-classification model, an interactive dashboard, and Gemini-powered summaries and business recommendations.

The project focuses on Arabic dialects, informal expressions, spelling and grammatical mistakes, incomplete sentences, and varied writing styles found in real customer feedback.

## Project Overview

Businesses receive large volumes of customer reviews, making it difficult to identify recurring issues and understand customer sentiment. AraInsights provides a workflow to:

- Classify Arabic customer reviews as **positive** or **negative** using a fine-tuned language model.
- Explore sentiment results through an interactive dashboard.
- Generate review summaries and business recommendations using the Gemini API.
- Link generated insights to the original Arabic customer quotes and review IDs for traceability.

**Note:** The final dataset and deployed classifier use two sentiment classes: positive and negative. Neutral reviews were excluded during preprocessing.

## Dataset

The project used Arabic customer reviews collected from different companies. From 40,046 original records, 5,000 reviews were selected for the final dataset.

| Dataset detail | Value |
|---|---:|
| Original records | 40,046 |
| Final dataset | 5,000 reviews |
| Positive reviews | 2,500 |
| Negative reviews | 2,500 |
| Training set | 4,000 (80%) |
| Validation set | 500 (10%) |
| Test set | 500 (10%) |
| Sentiment classes | 2 (positive, negative) |

We used the [Arabic Company Reviews (عربي)](https://www.kaggle.com/dsv/4225259) dataset, published on Kaggle in 2022.

**Reference:**

Fahd Seddik, Marwan Salah, Abanoub Samir, Jack Mahfouz, Mohamed Galal, Abdelrahman Aymen, Youssef Amr, George Bassem, Mohamed Khairy, Ahmed Taha, Laila Hamdy, Ahmed Mahmoud, Mahmoud Hesham, Mohamed Ali, Lojain Wail, Bassel Essam, and Fouad Ahmed. (2022). *Arabic Company Reviews (عربي)* [Dataset]. Kaggle. https://doi.org/10.34740/KAGGLE/DSV/4225259

**BibTeX:**

```bibtex
@misc{fahd_seddik_marwan_salah_abanoub_samir_jack_mahfouz_mohamed_galal_abdelrahman_aymen_youssef_amr_george_bassem_mohamed_khairy_ahmed_taha_et_al__2022,
    title={Arabic Company Reviews (عربي)},
    url={https://www.kaggle.com/dsv/4225259},
    DOI={10.34740/KAGGLE/DSV/4225259},
    publisher={Kaggle},
    author={Fahd Seddik and Marwan Salah and Abanoub Samir and Jack Mahfouz and Mohamed Galal and Abdelrahman Aymen and Youssef Amr and George Bassem and Mohamed khairy and Ahmed taha and Laila Hamdy and Ahmed Mahmoud and Mahmoud Hesham and Mohamed Ali and Lojain Wail and Bassel Essam and Fouad Ahmed},
    year={2022}
}
```
### Data Preprocessing

The final dataset was cleaned through the following steps:

1. **Sentiment filtering:** Excluded neutral reviews.
2. **Text cleaning:** Removed irrelevant, incomplete, and English-only reviews.
3. **Duplicate and emoji removal:** Removed exact duplicates and emojis.
4. **Label validation:** Checked sentiment consistency and removed invalid or empty reviews.
5. **Advanced cleaning:** Corrected manually identified mislabeled reviews and removed noisy, unintelligible, and very short text.

The final dataset contains 5,000 balanced reviews, with 2,500 positive and 2,500 negative examples.

## Model Training

AraInsights applies **Supervised Fine-Tuning (SFT)** to small language models for Arabic sentiment classification. The models were trained and evaluated using the same dataset splits, prompts, and configurations to support a fair comparison.

### Models Compared

- Qwen 2.5 3B
- Gemma 4 E2B Instruct (`google/gemma-4-E2B-it`)

The training process included prompt preparation, hyperparameter configuration, fine-tuning, checkpoint selection based on validation loss, and evaluation against the test set.

### Training Configuration

| Parameter | Value |
|---|---:|
| Training epochs | 3 |
| Training batch size per device | 2 |
| Evaluation batch size per device | 2 |
| Gradient accumulation steps | 4 |
| Learning rate | 1e-4 |
| Weight decay | 0.01 |
| Optimizer | `paged_adamw_8bit` |
| Evaluation strategy | `epoch` |
| Save strategy | `epoch` |
| Best-model metric | `eval_loss` (lower is better) |
| Logging steps | 20 |
| FP16 | Enabled |
| Gradient checkpointing | Enabled |

The fine-tuning workflow used LoRA and AdamW-related configuration, as described in the presentation.

### Evaluation Results

The following results are from the presentation's final base-model versus SFT comparison.

| Model | Accuracy (Base) | Accuracy (SFT) | Macro F1 (Base) | Macro F1 (SFT) |
|---|---:|---:|---:|---:|
| Qwen 2.5 3B | 87.80% | 89.80% | 87.70% | 89.73% |
| Gemma 4 E2B | 91.60% | **93.40%** | 91.58% | **93.40%** |

**Best-performing model:** Gemma 4 E2B after SFT, with **93.40% accuracy** and **93.40% Macro F1** on the reported evaluation.

Compared with Qwen 2.5 3B after SFT, Gemma 4 E2B achieved a 3.60 percentage-point higher accuracy and a 3.67 percentage-point higher Macro F1.

### Sentiment Classification Prompt

The classification prompt instructs the model to understand Arabic dialects and informal expressions, spelling and grammatical mistakes, incomplete sentences, and missing punctuation. It also instructs the model to:

- Understand the original review without correcting or rewriting it.
- Classify the sentiment expressed in the review.
- Avoid inventing information.
- Return valid JSON using exactly one of the labels: `positive` or `negative`.

## Model Deployment

The fine-tuned Gemma model and LoRA adapter were published on Hugging Face Hub.

| Deployment detail | Value |
|---|---|
| Platform | Hugging Face Hub |
| Repository | [Manarbhhh/arainsights-gemma4-sentiment-lora](https://huggingface.co/Manarbhhh/arainsights-gemma4-sentiment-lora) |
| Base model | `google/gemma-4-E2B-it` |
| Method | SFT + LoRA |
| Task | Arabic review sentiment classification (positive / negative) |
| License shown on model page | Apache-2.0 |

## Platform and Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| HTML | Page structure and input controls |
| CSS | Interface styling and Arabic right-to-left layout support |
| JavaScript | User interactions, API requests, and interactive results |

### Backend and Runtime

| Technology / Service | Purpose |
|---|---|
| FastAPI + Python | Connects the interface to AI services and returns JSON results |
| Hugging Face | Loads the Gemma base model and the team's trained LoRA adapter |
| Google Colab | Runs the prototype server and sentiment model |
| Gemini API | Generates review summaries and business recommendations |

## Application Workflow

1. **Submit reviews:** Enter Arabic reviews manually or upload a CSV file.
2. **Classify sentiment:** The fine-tuned Gemma model, using the team's LoRA adapter, predicts positive or negative sentiment.
3. **Generate insights:** Gemini processes the original reviews together with their sentiment labels and review IDs to produce summaries and recommendations.
4. **Explore results:** Review the dashboard, use charts and filters, inspect individual reviews, and export results as CSV.

### Gemini Integration

The Gemini API is used for summaries and recommendations, not for the sentiment classification step. Its inputs include the original reviews, review IDs, and sentiment labels. It returns structured JSON for the interface.

Generated insights are designed to include supporting Arabic customer quotes and review IDs so users can trace recommendations back to customer feedback.

The presentation includes an illustrative example of a complaint summary and recommendation; it is explicitly identified as an example, not a recorded Gemini output.

## Integration Check

The presentation reports an integration test using a batch of **99 reviews**:

| Result | Count |
|---|---:|
| Reviews processed and exported | 99 |
| Positive predictions | 39 |
| Negative predictions | 60 |

The integration checks also covered:

- Structured JSON output, review IDs, and exact quotes.
- Service fallback so sentiment results remain available.
- Processing progress and error states.
- Keeping the API key as a hidden backend input.

**Important:** This 99-review batch demonstrates application integration and export. It is not a model-accuracy evaluation; the presentation states that model accuracy requires a labelled test set.

## Team

| Team member | Project role |
|---|---|
| Wateen Alotaibi | EDA & Data Preprocessing |
| Rimas Almuaddi | EDA & Data Preprocessing |
| Ghadi Shaheen | Training Models & Backend |
| Manar Alharbi | Training Models & Backend |
| Feras Alsharif | Frontend & LLM Integration |

## Project Scope

AraInsights brings together three components:

- **Arabic sentiment analysis:** Binary positive/negative classification using a fine-tuned language model.
- **Interactive dashboard:** Review submission, analysis results, charts, filters, review exploration, and CSV export.
- **AI-powered business insights:** Gemini-generated summaries and recommendations grounded in the submitted reviews and their sentiment results.

---

*AraInsights — Intelligent Arabic Review Analytics for Business Insights*  
*Samsung Innovation Campus – AI Program | Samsung Innovation Campus × Misk Foundation*
