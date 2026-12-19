# 🤖 AI-Based Resume Screening System

An intelligent resume screening application that analyzes resumes, evaluates candidate relevance, and ranks applicants based on their similarity to a given job description.

Built using Python, Machine Learning, and Streamlit.

## 📌 Project Overview

The AI-Based Resume Screening System automates the initial resume evaluation process by extracting information from PDF resumes and comparing it with a provided job description.

The application uses Natural Language Processing (NLP) techniques and TF-IDF-based similarity scoring to help identify candidates whose resumes are more relevant to the job requirements.

## ✨ Key Features

- 📄 **PDF Resume Upload:** Upload and analyze multiple resumes.
- 🧠 **Resume Parsing:** Extract text from PDF resumes.
- 🎯 **Matching Score:** Calculate resume relevance using TF-IDF and cosine similarity.
- 🔍 **Skill Extraction:** Identify technical skills from resumes.
- ✅ **Skill Matching:** Display matched and missing skills.
- 🏆 **Candidate Ranking:** Rank candidates according to matching scores.
- 📊 **Analytics Dashboard:** View candidate statistics and matching scores.
- 📥 **CSV Export:** Download screening results for further analysis.
- 🎨 **Interactive Interface:** User-friendly dashboard developed using Streamlit.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Web application interface |
| Pandas | Data processing |
| NumPy | Numerical operations |
| Scikit-learn | TF-IDF and cosine similarity |
| PDFPlumber | PDF text extraction |
| NLP | Text processing and skill identification |

## 📂 Project Structure

```text
AI_RESUME_SCREENING/
│
├── app.py
├── resume_parser.py
├── matching.py
├── skill_extractor.py
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/dityasingh2005-afk/AI-Resume-Screening-System.git
```

### 2. Navigate to the project directory

```bash
cd AI-Resume-Screening-System
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

For Windows:

```bash
venv\Scripts\activate
```

### 5. Install the required libraries

```bash
pip install -r requirements.txt
```

### 6. Run the application

```bash
python -m streamlit run app.py
```

The application will open in your web browser.

## 🚀 How It Works

1. Enter the job description into the application.
2. Upload one or more PDF resumes.
3. The system extracts text from each resume.
4. TF-IDF and cosine similarity are used to calculate matching scores.
5. The system identifies matched and missing skills.
6. Candidates are ranked according to their matching scores.
7. View the screening results and download the report as a CSV file.

## 🧠 Matching Methodology

The system uses:

- **TF-IDF (Term Frequency-Inverse Document Frequency):** Converts text documents into numerical feature representations.
- **Cosine Similarity:** Measures the similarity between the job description and each resume.
- **Keyword-Based Skill Extraction:** Identifies predefined technical skills in the extracted text.

## 🔮 Future Enhancements

- Integration of advanced NLP models.
- Support for DOCX resume formats.
- Improved skill extraction using Named Entity Recognition.
- Resume classification using trained machine learning models.
- Candidate experience and education analysis.
- Enhanced candidate evaluation and reporting.

## ⚠️ Limitations

- Currently supports PDF resumes.
- Scanned PDF documents may require OCR.
- Skill extraction uses a predefined keyword dictionary.
- Matching scores indicate textual similarity, not a definitive measure of candidate suitability.

This application is intended as a recruitment assistance tool. Final hiring decisions should always involve human evaluation.

## 👩‍💻 Author

**Ditya Singh**

Artificial Intelligence and Machine Learning Student

GitHub: [dityasingh2005-afk](https://github.com/dityasingh2005-afk)

## 📄 License

This project is licensed under the MIT License.
