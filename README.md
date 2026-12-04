# AraInsights — Intelligent Arabic Review Analytics for Business Insights

**AI-Powered Arabic Customer Feedback Analysis**

Capstone Project | Samsung Innovation Campus × Misk Foundation

AraInsights is an AI-powered platform that transforms Arabic customer reviews into meaningful business insights. It combines fine-tuned Large Language Models (LLMs), sentiment classification, and generative AI to help businesses understand customer experiences, identify recurring complaints, and make data-driven decisions.

The platform is designed to handle real-world Arabic customer feedback, including dialects, informal expressions, spelling mistakes, grammatical errors, and incomplete sentences.

---

## Project Structure

```text
Intelligent-Arabic-Review-Analytics/
│
├── AraInsights.zip
│   └── AraInsights/
│       │
│       ├── dist/                       # Frontend application
│       │   ├── index.html              # Dashboard structure and interface
│       │   ├── styles.css              # Styling and responsive design
│       │   ├── app.js                  # Frontend logic and API integration
│       │   ├── config.js               # Application configuration
│       │   └── i18n.js                 # Arabic and English translations
│       │
│       ├── backend/                    # Backend application
│       │   ├── __init__.py             # Python package initialization
│       │   ├── app.py                  # FastAPI application and endpoints
│       │   ├── insights.py             # Gemini-powered business insights
│       │   ├── model.py                # Gemma model loading and inference
│       │   ├── schemas.py              # API request and response schemas
│       │   └── test_backend.py         # Backend tests
│       │
│       ├── AraInsights-Run-in-Colab.ipynb
│       │                               # Run the application in Colab
│       ├── requirements.txt            # Backend dependencies
│       ├── requirements-model.txt      # Machine learning dependencies
│       ├── .env.example                # Environment configuration template
│       ├── .gitignore                  # Git exclusion rules
│       └── README.md                   # Application documentation
│
├── dataset_Cleaning.ipynb
│   └── Dataset exploration, cleaning, and preparation
│
├── QwenFine_tuning-2.ipynb
│   └── Qwen 2.5 3B fine-tuning and evaluation
│
├── AraInsights_Gemma4_E2B_FineTuning_With
│   deplyement .ipynb
│   └── Gemma 4 E2B fine-tuning, evaluation, and deployment
│
├── AraInsights_Gemma4_Model_Access_Guide.pdf
│   └── Instructions for accessing the fine-tuned model
│
└── README.md
```

---

## Overview

Businesses receive large volumes of customer feedback across different platforms. Manually analyzing these reviews makes it difficult to identify recurring problems and understand customer satisfaction.

AraInsights addresses this challenge through three integrated components:

- **Arabic Sentiment Analysis:** Classifies customer reviews into positive and negative sentiments using a fine-tuned Gemma language model.
- **Interactive Analytics Dashboard:** Visualizes sentiment distribution and allows users to explore individual reviews and export results.
- **AI-Powered Business Insights:** Uses Google's Gemini API to summarize customer feedback, identify positive aspects and recurring complaints, and generate actionable recommendations.

Unlike conventional sentiment analysis tools, AraInsights connects generated insights to original customer reviews through supporting quotations and review IDs.

---

## Key Features

### 1. Arabic Sentiment Classification

- Fine-tuned Gemma 4 E2B Instruct model.
- LoRA-based Supervised Fine-Tuning (SFT).
- Binary sentiment classification: Positive and Negative.
- Designed to understand Arabic dialects and informal customer expressions.
- Processes multiple reviews in a single request.

### 2. Interactive Analytics Dashboard

- Bilingual interface (Arabic and English).
- Arabic right-to-left (RTL) layout.
- Manual review submission.
- CSV file upload and review-column selection.
- Sentiment distribution visualization.
- Individual review exploration.
- Positive and negative sentiment filtering.
- CSV export of classification results.

### 3. AI-Powered Business Insights

- Automatic customer feedback summarization.
- Identification of positive customer experiences.
- Detection of recurring complaints.
- Actionable business recommendations.
- Supporting Arabic customer quotations.
- Traceability through original review IDs.
- Arabic and English insight generation.

### 4. Reliability and Validation

- Structured JSON responses.
- Review ID validation.
- Evidence and quotation verification.
- Request-size and input validation.
- Error handling for unavailable model services.
- Sentiment classification remains available when the optional Gemini service is unavailable.

---

## System Architecture

AraInsights follows a frontend-backend architecture that integrates a fine-tuned language model with an external generative AI service.

```text
              User
               |
               v
       AraInsights Dashboard
        HTML / CSS / JavaScript
               |
               v
          FastAPI Backend
               |
       +-------+-------+
       |               |
       v               v
  Gemma 4 E2B       Gemini API
  + LoRA Adapter    (Optional)
       |               |
       v               v
  Sentiment        Business Insights
  Classification   and Recommendations
       |               |
       +-------+-------+
               |
               v
        Structured Results
               |
               v
       Interactive Dashboard
```

### Processing Workflow

1. Users enter Arabic reviews manually or upload a CSV file.
2. The frontend sends the reviews to the FastAPI backend.
3. The fine-tuned Gemma model classifies each review as positive or negative.
4. The backend calculates sentiment statistics.
5. The original reviews, review IDs, and predicted sentiment labels are optionally sent to Gemini.
6. Gemini generates summaries, positive highlights, complaints, and recommendations.
7. The backend validates the generated evidence against the original reviews.
8. Results are returned to the frontend and displayed in the analytics dashboard.

---

## Dataset

The project uses the **Arabic Company Reviews Dataset**, containing customer feedback collected from different companies.

The original dataset contains 40,046 records. A subset of 5,000 reviews was selected and prepared for model training.

| Dataset Detail | Value |
|---|---:|
| Original records | 40,046 |
| Final dataset | 5,000 |
| Positive reviews | 2,500 |
| Negative reviews | 2,500 |
| Training set | 4,000 (80%) |
| Validation set | 500 (10%) |
| Test set | 500 (10%) |
| Sentiment classes | 2 |

### Data Preprocessing

The preprocessing pipeline included:

1. **Sentiment filtering:** Excluded neutral reviews.
2. **Text cleaning:** Removed irrelevant, incomplete, and English-only reviews.
3. **Duplicate removal:** Removed duplicate reviews and emojis.
4. **Label validation:** Checked sentiment consistency and removed invalid or empty records.
5. **Advanced cleaning:** Corrected manually identified mislabeled reviews and removed noisy, unintelligible, and very short text.

The final dataset is balanced, containing 2,500 positive and 2,500 negative reviews.

**Important:** The final classifier supports binary sentiment classification. Neutral reviews were excluded during preprocessing.

---

## Model Development and Fine-Tuning

AraInsights applies Supervised Fine-Tuning (SFT) to small language models for Arabic sentiment classification.

Two models were compared using the same dataset splits, prompts, and training configurations.

### Models Compared

- Qwen 2.5 3B
- Gemma 4 E2B Instruct (`google/gemma-4-E2B-it`)

### Fine-Tuning Approach

The training workflow included:

1. Preparing classification prompts.
2. Configuring model hyperparameters.
3. Applying LoRA for parameter-efficient fine-tuning.
4. Training using Supervised Fine-Tuning.
5. Selecting the best checkpoint based on validation loss.
6. Evaluating the base and fine-tuned models on the test set.

### Training Configuration

| Parameter | Value |
|---|---|
| Training epochs | 3 |
| Training batch size per device | 2 |
| Evaluation batch size per device | 2 |
| Gradient accumulation steps | 4 |
| Learning rate | 1e-4 |
| Weight decay | 0.01 |
| Optimizer | paged_adamw_8bit |
| Evaluation strategy | Epoch |
| Save strategy | Epoch |
| Best-model metric | eval_loss |
| Logging steps | 20 |
| FP16 | Enabled |
| Gradient checkpointing | Enabled |

### Model Evaluation

The following table presents the reported base-model versus fine-tuned model comparison.

| Model | Accuracy (Base) | Accuracy (SFT) | Macro F1 (Base) | Macro F1 (SFT) |
|---|---:|---:|---:|---:|
| Qwen 2.5 3B | 87.80% | 89.80% | 87.70% | 89.73% |
| Gemma 4 E2B | 91.60% | **93.40%** | 91.58% | **93.40%** |

### Selected Model

**Gemma 4 E2B Instruct + LoRA**

The fine-tuned Gemma model achieved:

- Accuracy: **93.40%**
- Macro F1-score: **93.40%**

It outperformed the fine-tuned Qwen model by 3.60 percentage points in accuracy and 3.67 percentage points in Macro F1-score.

Gemma 4 E2B was therefore selected for the final application.

---

## Model Deployment

The selected fine-tuned model and its LoRA adapter were published on Hugging Face Hub.

| Configuration | Value |
|---|---|
| Base Model | `google/gemma-4-E2B-it` |
| Fine-tuned Adapter | `Manarbhhh/arainsights-gemma4-sentiment-lora` |
| Fine-Tuning Method | SFT + LoRA |
| Task | Arabic Binary Sentiment Classification |
| Labels | Positive / Negative |
| Model Hosting | Hugging Face Hub |

The backend loads the original Gemma model and the team's trained adapter at runtime.

Model weights are downloaded separately and are not included in the repository.

---

## Gemini Integration

AraInsights integrates Google's Gemini API to transform classified customer feedback into business insights.

Gemini is responsible for generating:

- Overall customer feedback summaries.
- Positive customer highlights.
- Recurring complaints.
- Practical business recommendations.

### Evidence-Based Generation

To improve traceability and reduce unsupported recommendations, the integration uses structured JSON output.

Each generated insight must include:

- A description of the finding.
- Supporting review IDs.
- Exact quotations from the original customer reviews.

The backend validates the generated response against the submitted reviews. Unsupported quotations and unknown review IDs are rejected.

Gemini is used exclusively for insight generation, not sentiment classification.

If the Gemini service is unavailable or not configured, the sentiment classification results remain available.

---

## Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and responsive interface |
| JavaScript | Application logic and API integration |

### Backend

| Technology | Purpose |
|---|---|
| Python | Backend implementation |
| FastAPI | REST API and application server |
| Pydantic | Input and output validation |
| Uvicorn | ASGI server |

### Artificial Intelligence

| Technology | Purpose |
|---|---|
| Gemma 4 E2B Instruct | Arabic sentiment classification |
| Qwen 2.5 3B | Comparative model experimentation |
| Hugging Face Transformers | Model loading and inference |
| PEFT | LoRA adapter integration |
| PyTorch | Deep learning framework |
| Google Gemini API | Summarization and business recommendations |

### Development and Deployment

- Google Colab
- Hugging Face Hub
- Git and GitHub
- Python Virtual Environments

---

## Getting Started

### Option 1: Google Colab

The repository includes notebooks covering dataset preparation, model fine-tuning, evaluation, deployment, and application execution.

1. Open the required `.ipynb` notebook in Google Colab.
2. Select a GPU runtime when required.
3. Execute the notebook cells in order.
4. Provide the required configurations and API keys.
5. Wait for the model and application to initialize.

For the complete application, use `AraInsights-Run-in-Colab.ipynb` inside the extracted application source.

**Note:** The initial model download is approximately 10.25 GB, plus the LoRA adapter. GPU availability and runtime limits depend on Google Colab.

### Option 2: Run Locally

A GPU-enabled environment is recommended for model inference.

**1. Clone the repository**

```bash
git clone https://github.com/csstudentkaum/Intelligent-Arabic-Review-Analytics-for-Business-Insights-.git

cd Intelligent-Arabic-Review-Analytics-for-Business-Insights-
```

**2. Extract the application source**

Extract `AraInsights.zip` and navigate to the application directory:

```bash
unzip AraInsights.zip
cd AraInsights
```

**3. Create a virtual environment**

```bash
python -m venv .venv
```

Activate it:

```bash
# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

**4. Install dependencies**

```bash
pip install -r requirements.txt
pip install -r requirements-model.txt
```

**5. Configure environment variables**

```bash
cp .env.example .env
```

Configure the optional Gemini API key and other runtime settings in `.env`.

| Variable | Description |
|---|---|
| `HF_TOKEN` | Optional Hugging Face access token |
| `GEMINI_API_KEY` | Optional Gemini API key |
| `GEMINI_MODEL` | Gemini model identifier |
| `MODEL_DEVICE` | Device selection (`auto`, `cuda`, `mps`, or `cpu`) |
| `ALLOW_CPU` | Allows CPU inference when set to `1` |
| `ALLOWED_ORIGINS` | Optional CORS origins for separately hosted frontends |

**6. Start the application**

```bash
uvicorn backend.app:app --host 127.0.0.1 --port 8000
```

Open:

`http://127.0.0.1:8000`

API documentation:

`http://127.0.0.1:8000/api/docs`

Health check:

`http://127.0.0.1:8000/api/health`

The first analysis triggers model loading and downloading if the model is not already cached.

---

## API Reference

### Health Check

`GET /api/health`

Returns the backend service status, model state, and Gemini configuration status.

### Analyze Reviews

`POST /api/analyze`

Accepts Arabic customer reviews and returns sentiment predictions and optional business insights.

**Example request:**

```json
{
  "reviews": [
    {
      "id": "1",
      "text": "الخدمة ممتازة والموظفون متعاونون"
    },
    {
      "id": "2",
      "text": "الطلب تأخر والتوصيل سيئ"
    }
  ],
  "language": "ar",
  "insights_language": "en"
}
```

**Example response structure:**

```json
{
  "results": [
    {
      "id": "1",
      "sentiment": "positive"
    },
    {
      "id": "2",
      "sentiment": "negative"
    }
  ],
  "insights": null,
  "insights_status": "not_configured",
  "counts": {
    "total": 2,
    "positive": 1,
    "negative": 1
  },
  "model": "Manarbhhh/arainsights-gemma4-sentiment-lora"
}
```

The `insights` field contains the generated summary, positive highlights, complaints, and recommendations when Gemini is configured and available.

### API Input Constraints

- Maximum 100 reviews per request.
- Each review must contain Arabic text.
- Maximum 3,000 characters per review.
- Maximum 30,000 combined review characters.
- Review IDs must be unique.
- Reviews exceeding the model's 512-token input limit are rejected.
- Maximum request body size: 512 KB.

---

## Testing

Backend tests are implemented using Pytest and FastAPI TestClient.

Run the tests:

```bash
pip install pytest
python -m pytest backend/test_backend.py
```

The tests cover:

- Sentiment response parsing.
- Invalid model output handling.
- API request validation.
- Review ID consistency.
- Model-unavailable error handling.
- Gemini service failure handling.
- Evidence and quotation validation.
- Concurrent analysis protection.
- Frontend and backend integration.

### Integration Check

A separate application integration test processed a batch of 99 reviews.

| Result | Count |
|---|---:|
| Processed and exported reviews | 99 |
| Positive predictions | 39 |
| Negative predictions | 60 |

This test demonstrates application integration and export functionality. These counts are not model accuracy measurements.

---

## Limitations

- The classifier supports positive and negative sentiment only. Neutral reviews are not included.
- Model inference requires sufficient computational resources; a GPU runtime is recommended.
- Gemini-powered recommendations require a valid API key.
- Generated recommendations should be reviewed by business owners before implementation.
- Sentiment predictions may contain classification errors.
- The application source does not include a permanently hosted public model service.
- The static frontend preview uses predefined illustrative results rather than live model predictions.

---

## Project Information

**Project:** AraInsights — Intelligent Arabic Review Analytics for Business Insights

**Program:** Samsung Innovation Campus – AI Program

**Organization:** Samsung Innovation Campus × Misk Foundation

**Fine-Tuned Model:** [Hugging Face – AraInsights Gemma 4 Sentiment LoRA](https://huggingface.co/Manarbhhh/arainsights-gemma4-sentiment-lora)

---

*AraInsights — Turning Arabic customer feedback into actionable business insights.*
