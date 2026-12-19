# RecruitAI — Intelligent Resume Screening

An AI-assisted resume screening dashboard built with **Python** and **Streamlit**. RecruitAI extracts text from resumes, predicts a likely job-role category using a TF-IDF + Random Forest pipeline, and calculates a configurable role-fit score from model confidence, skill matches, experience, and role alignment.

> **Important:** This is a portfolio/demo project, not a validated hiring or decision-making system. The included classifier is trained on a small, hand-written sample dataset in `models/classifier.py`. Its predictions and fit scores should not be treated as objective measures of candidate ability. Always use human review and job-relevant, validated criteria.

## Features

- Upload resume files in **PDF, DOCX, or TXT** format.
- Extract and clean resume text.
- Identify contact details and selected skill keywords.
- Predict one of eight job-role categories: ML Engineer, Data Scientist, Frontend Developer, Backend Engineer, Data Engineer, DevOps Engineer, Product Manager, and Android Developer.
- Compare a resume against a selected target role using a composite heuristic fit score.
- Review candidate results and export the displayed results from the Streamlit interface.
- Run locally or build with Docker.

## Tech Stack

**Python**, **Streamlit**, **scikit-learn**, **TF-IDF**, **Random Forest**, **Pandas**, **NumPy**, **Plotly**, **PyMuPDF**, **python-docx**, **NLTK**, **Joblib**, **Docker**.

## How It Works

1. Upload a resume (PDF, DOCX, or TXT).
2. RecruitAI extracts text and applies basic text cleaning.
3. A saved scikit-learn pipeline transforms the text with TF-IDF and predicts a role with a Random Forest classifier.
4. The app extracts selected skill keywords and estimates years of experience using text patterns.
5. A composite fit score is calculated for the selected target role.
6. Results are shown in the Streamlit dashboard.

### Fit-score components

| Component | Weight |
|---|---:|
| Classifier confidence | 40% |
| Required-skill match | 35% |
| Experience heuristic | 15% |
| Role alignment | 10% |

The score is a project-specific heuristic, not a statistically validated hiring score. The experience component uses detected years of experience (capped at eight years).

### Verdict labels

- **Strong fit:** 80% or above (subject to the app's configured threshold)
- **Possible fit:** 60–79%
- **Not a fit:** below 60%

## Project Structure

```text
resume_screener/
├── app.py
├── requirements.txt
├── Dockerfile
├── .streamlit/
│   └── config.toml
├── models/
│   ├── __init__.py
│   ├── classifier.py
│   ├── resume_model.joblib
│   ├── label_encoder.joblib
│   └── README.md
├── utils/
│   ├── __init__.py
│   └── text_processing.py
├── sample_resumes/
│   └── (sample TXT resumes)
├── test_model.py
├── integration_test.py
└── performance_test.py
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Nkharshith/Intelligent-Resume-Screening-RecruitAI-.git
cd Intelligent-Resume-Screening-RecruitAI-/resume_screener
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch the application

```bash
streamlit run app.py
```

Then open the local URL shown in the terminal (usually `http://localhost:8501`).

### Optional: Train the model again

The repository includes serialized model files. To train a new model using the sample training data in `models/classifier.py`, run:

```bash
python -m models.classifier
```

This overwrites the saved model and label encoder. The current training examples are small demonstration samples; add a larger, representative, properly licensed dataset and evaluate it with a robust validation strategy before drawing conclusions about model quality.

## Run with Docker

From the `resume_screener` directory:

```bash
docker build -t recruitai .
docker run --rm -p 8501:8501 recruitai
```

Open `http://localhost:8501`.

## Screenshots

Add screenshots captured from your running application to a `screenshots/` folder, then uncomment/update the image links below. Do not use illustrative stock images as if they were screenshots of the actual app.

<!--
### Dashboard
![RecruitAI dashboard](screenshots/dashboard.png)

### Resume upload
![Resume upload screen](screenshots/resume-upload.png)

### Screening results
![Candidate screening results](screenshots/screening-results.png)
-->

## Testing Notes

The archive contains `test_model.py`, `integration_test.py`, and `performance_test.py`. Review and strengthen these before treating them as a formal test suite: the current model test uses fixed sample values, the integration script prints predefined pass messages, and the performance script measures a simulated delay rather than end-to-end model inference.

## Responsible Use & Privacy

- Use synthetic or consented sample resumes in demos.
- Do not commit real candidate resumes, phone numbers, email addresses, or other personal information.
- Do not use automated predictions as the sole basis for hiring decisions.
- Review model behavior for bias and validate performance on representative data before any real-world use.

## Author

**Nulakani Kumara Harshith**

GitHub: [@Nkharshith](https://github.com/Nkharshith)

---
