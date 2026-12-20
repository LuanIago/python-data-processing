# 📚 Assignment 04 — Data Structures, Error Handling, and Web Services with Python

## 📖 About the Project

This repository contains the fourth assignment developed for the **Python for Data Processing** course. It consists of two Jupyter Notebooks originally structured for Deepnote and adapted to run locally in **VS Code**:

1. **`Assessment.ipynb`** — Exercises **01–14** and **16**, covering Python data structures, file I/O, JSON pivoting, exception handling, building a local Flask web service (`GET /produtos-comuns`), and querying an AI endpoint via the OpenRouter API.
2. **`Web Service.ipynb`** — Exercise **15**, acting as an HTTP client that consumes the local Flask route using the `requests` library.

The workflow simulates real-world data engineering and backend developer tasks, emphasizing defensive programming, clean separation between domain logic and HTTP routing, and secure credential management with environment variables.

---

## 🎯 Main Objectives

- Master persistent storage formats (`.txt`, `.json`) and in-memory collection workflows
- Extract and clean raw data through pattern slicing and normalization techniques
- Construct reliable local web routing components using Flask
- Consume local and external REST endpoints using `requests`
- Integrate third-party AI APIs securely with `.env` environment variables
- Apply explicit exception handling (`try/except/else/finally`) to isolate runtime anomalies
- Transform flat transactional logs into structured, pivoted datasets for reporting

---

## 🛠️ Technologies Used

- **Python 3**
- **Jupyter Notebook** (VS Code)
- **Flask** — local web micro-framework
- **Requests** — HTTP client library
- **python-dotenv** — environment variable management
- **OpenRouter API** — LLM endpoint (`openrouter/free`)

---

## ⚙️ Setup & Installation

### 1. Install Dependencies
With your virtual environment (`.venv`) activated, install the required packages:

```bash
pip install -r requirements.txt
```

*(If running directly inside a Jupyter Notebook cell, use `%pip install flask requests python-dotenv` to ensure packages are installed in the active kernel.)*

### 2. Configure Environment Variables (Exercise 16)
Exercise 16 requires an API key from [OpenRouter](https://openrouter.ai/keys):

1. Copy `.env.example` and rename the copy to `.env`.
2. Replace the placeholder value with your own key:
   ```env
   OPENROUTER_API_KEY=your_api_key_here
   ```
3. Ensure `.env` is listed in `.gitignore` so your key is never committed to GitHub.

### 3. Run the Local Web Service (Exercises 14 & 15)
1. In **`Assessment.ipynb`**, execute the Flask setup cell, Exercise 13 (defines `GET /produtos-comuns`), and Exercise 14 (starts the server on `http://127.0.0.1:8080`). Keep Exercise 14 running.
2. Open **`Web Service.ipynb`** (separate kernel) and run Exercise 15 to fetch and display the shared products from `http://127.0.0.1:8080/produtos-comuns`.

---

## 🧩 Exercises Summary

### Part A — Pure Python, Files, JSON & Error Handling (`Assessment.ipynb`)
- **Ex 01 (Logistics Tracking):** Slices `OONNNNUF` tracking codes to separate origin, number, and destination state, counting national and `SP` deliveries.
- **Ex 02 (Service Queue):** Manages a mutable list queue by removing served clients, inserting a priority ticket at the front, and appending new arrivals.
- **Ex 03 (Workshops):** Uses `set` operations (`union`, `intersection`, `difference`) to analyze attendance across two workshops.
- **Ex 04 (Digital Storefront):** Filters in-stock items and applies a 10% discount to prices above R$ 100.00 using list comprehensions and builds a `{name: price}` dictionary.
- **Ex 05 (Data Cleaning):** Cleans dirty semicolon-separated records via a custom function and formats aligned output with f-strings.
- **Ex 06 (Marathon Registrations):** Parses `inscricoes.txt`, handles invalid rows with `try/except ValueError`, filters adults (`>= 18`), writes `aprovados.txt`, and prints counts.
- **Ex 07 (Class Grades):** Computes student averages, overall average, and top student from a nested matrix, justifying dictionaries for `name -> average` lookup.
- **Ex 08 (E-commerce Orders):** Reads `pedidos.json`, calculates order totals, filters orders above R$ 100.00, and aggregates total spending per customer.
- **Ex 09 (Debugging & Resilience):** Refactors buggy grade-averaging and queue-summing scripts using `ZeroDivisionError`, `TypeError`, `ValueError`, and `IndexError` handling with explanatory comments.
- **Ex 10 (Sales Pivoting):** Reads `vendas.json` with error handling, pivots data into `{month: {product: total_qtd}}`, and identifies the top-selling product per month chronologically.
- **Ex 11 (Log Incident Scanner):** Parses `log.txt` and detects consecutive `ERROR` events per user without an intermediate `INFO`/`WARN` recovery event.
- **Ex 12 (Customer Deduplication):** Normalizes emails and phone numbers, tracks seen values in a `set`, and splits records into unique entries and discarded duplicates with the duplicate field reason.

### Part B — Web Services & AI Integration
- **Ex 13 (`Assessment.ipynb`):** Defines `GET /produtos-comuns` on the Flask `app`, delegating set intersection logic to a helper function and returning JSON via `json.dumps()`.
- **Ex 14 (`Assessment.ipynb`):** Runs the local Flask development server on `host='0.0.0.0'`, `port=8080`.
- **Ex 15 (`Web Service.ipynb`):** Sends an HTTP `GET` request to `http://127.0.0.1:8080/produtos-comuns`, handles `JSONDecodeError`, and prints the common products (`Fone, Mouse, Teclado`).
- **Ex 16 (`Assessment.ipynb`):** Loads `OPENROUTER_API_KEY` via `python-dotenv`, sends a `POST` request to OpenRouter (`openrouter/free`), and prints the AI response.

---

## 📂 Folder Structure

```text
assignment-04/
├── Assessment.ipynb
├── Web Service.ipynb
├── README.md
├── inscricoes.txt      # generated by Ex 06 setup cell
├── aprovados.txt       # output file (Ex 06)
├── pedidos.json        # generated by Ex 08 setup cell
├── vendas.json         # generated by Ex 10 setup cell
└── log.txt             # generated by Ex 11 setup cell
```

---

## 🚀 Learning Outcomes

- Developing resilient data pipelines using clean parsing, comprehensions, and string manipulation
- Selecting appropriate collections (`list`, `set`, `dict`) based on uniqueness and lookup needs
- Handling anomalies safely with targeted exception blocks (`try/except/else/finally`)
- Decoupling business logic from web transport layers in Flask routes
- Communicating between local services and external AI APIs using `requests`
- Managing API credentials safely with `.env`, `.env.example`, and `.gitignore`

---

## 👨‍💻 Author

Developed by **Luan Marques** as part of the Python for Data Processing coursework.
