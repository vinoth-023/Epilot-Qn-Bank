
# 📚 Epilot Qn Bank Scraping

## 📌 Overview

This project scrapes **question bank data** from the Epilot platform.
It automates the collection of **questions, options, correct answers, and explanations**, making it easy to structure and reuse the data for practice tests or analytics.

---

## ⚙️ Key Features

* **Automated Question Extraction** → Scrapes questions and their corresponding multiple-choice options.
* **Answer Identification** → Extracts the correct answer and solution/explanation (if available).
* **Organized Output** → Data stored in structured tabular format (CSV/Excel/Firestore).
* **Reusable Dataset** → Suitable for quizzes, mock tests, or training apps.

---

## 🔄 Workflow

1. **Input** → Provide Epilot Qn Bank URL(s).
2. **Scraper loads** the pages using Puppeteer/Python requests.
3. **Extracts data fields**:

   * Question Text
   * Multiple-choice Options
   * Correct Answer
   * Explanation (if available)
4. **Data stored** into Firestore or exported as CSV/Excel.
5. **Frontend** (optional) → Can display questions in a quiz-like interface.

---

## 📸 Sample Output Screenshots

![WhatsApp Image 2025-09-09 at 22 18 39_7d2e68fc](https://github.com/user-attachments/assets/1184aba6-a627-4361-896e-239c0f66bdc7)
![WhatsApp Image 2025-09-09 at 22 18 40_28ef8313](https://github.com/user-attachments/assets/8c414b39-c483-4d1a-865a-6a777e66ffe3)
![WhatsApp Image 2025-09-09 at 22 18 39_fcf25682](https://github.com/user-attachments/assets/96e47017-5629-4ea7-b2d6-c21d03e362d3)
![WhatsApp Image 2025-09-09 at 22 18 40_df5a8e17](https://github.com/user-attachments/assets/73eebfaa-518e-4e7d-9f8b-d68c201bb695)

---

## 🚀 Tech Stack

* **Python + BeautifulSoup/Selenium** → Scraping
* **Pandas** → Data cleaning & structuring
* **Excel/CSV Export** → Offline dataset use

---

## ✅ Use Cases

* **Mock Exams** → Build custom test engines.
* **E-learning Apps** → Power quiz and training platforms.
* **Data Analysis** → Study trends in questions and topics.
