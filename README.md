# # Resume Screening System

Ranks candidate resumes against a job description using TF-IDF and cosine similarity, and reports matched and missing skills for each candidate.

## How it works
1. Resumes and the job description are cleaned: lowercased, non-letters removed, stopwords removed (NLTK).
2. All documents are converted to TF-IDF vectors.
3. Cosine similarity between each resume and the job description gives the match score.
4. A skill list (python, machine learning, nlp, sql, data analysis, tensorflow) is checked against each resume to list matched and missing skills.
5. Candidates are ranked by score and printed.

## Input
Sample resumes and a sample job description are defined at the top of the script as a dictionary and a string. Edit them to screen other candidates or roles.

## Tech stack
- Python
- NLTK, scikit-learn, NumPy

## Getting started
1. Clone the repository and open its folder.
2. Install dependencies:
   pip install -r requirements.txt
3. Run the script:
   python <script-name>.py
   (NLTK stopwords download automatically on first run.)

## Limitations
- Skill matching is exact substring matching on a fixed skill list.
- TF-IDF measures word overlap and does not capture meaning, for example "ML" vs "machine learning".
- Resumes are sample text, not parsed from PDF or Word files.

## Future improvements
- Read resumes from PDF/DOCX or a folder of files
- Extract skills automatically instead of using a fixed list
- Use sentence embeddings for semantic matching
