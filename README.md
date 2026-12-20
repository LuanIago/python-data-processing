🇧🇷 [Português](README.pt-br.md) | 🇺🇸 English

# 📊 Python for Data Processing

This repository contains the assignments and exercises developed during the **Python for Data Processing** course (Engenharia de Software — Instituto Infnet), focused on building a solid foundation in data manipulation, defensive programming, local web services, and API integration using Python.

## 🎯 Objective

The goal of this repository is to document my learning process while applying Python to data-related problems, focusing on:

- Data manipulation and normalization
- Logical problem solving
- Code organization and separation of concerns
- Practical application of concepts through real-world simulations

## 📚 Topics Covered

During this course, I worked with:

- Strings, lists, tuples, dictionaries, and sets
- List comprehensions and conditional expressions
- File handling (`.txt` and `.json`)
- Data cleaning, deduplication, and pivoting
- Error handling (`try` / `except` / `else` / `finally`)
- Local web services and routing with **Flask**
- HTTP requests using **`requests`**
- External AI API integration (**OpenRouter API**)
- Environment variable management with **`python-dotenv`** (`.env` / `.env.example`)

## 📂 Repository Structure

```text
python-data-processing/
├── assignment-01/
│   ├── README.md
│   └── Teste de Performance - 1.ipynb
├── assignment-02/
│   ├── README.md
│   └── Teste de Performance - 2.ipynb
├── assignment-03/
│   ├── README.md
│   ├── Teste de Performance - 3.ipynb
│   ├── acessos.txt
│   ├── biblioteca.json
│   ├── boletim.txt
│   ├── cadastros.txt
│   ├── cardapio.json
│   ├── mensagens.txt
│   ├── pedidos.json
│   ├── pedidos_pendentes.json
│   ├── remetentes.json
│   ├── usuario.json
│   ├── vendas.txt
│   └── vendas_altas.txt
├── assignment-04/
│   ├── README.md
│   ├── Assessment.ipynb
│   ├── Web Service.ipynb
│   ├── aprovados.txt
│   ├── inscricoes.txt
│   ├── log.txt
│   ├── pedidos.json
│   └── vendas.json
├── .env.example
├── .gitignore
├── LICENSE
├── README.md
├── README.pt-br.md
└── requirements.txt
```

- [`assignment-01`](assignment-01/) → Python Fundamentals for Data Processing
- [`assignment-02`](assignment-02/) → Intermediate Data Processing with Python
- [`assignment-03`](assignment-03/) → Sets, Files, and JSON Processing with Python
- [`assignment-04`](assignment-04/) → Data Structures, Error Handling, and Web Services with Python

## ⚙️ Running Locally

To run the notebooks locally (especially `assignment-04`, which uses Flask, `requests`, and `python-dotenv`):

1. Clone this repository and activate a Python virtual environment (`.venv`).
2. Install the dependencies from the repository root:
   ```bash
   pip install -r requirements.txt
   ```
3. For **Assignment 04 — Exercise 16**, copy `.env.example` to `.env` (in the repository root) and add your own [OpenRouter](https://openrouter.ai/keys) API key:
   ```env
   OPENROUTER_API_KEY=your_api_key_here
   ```

## 🚀 Progress

All four coursework assignments are completed and documented inside this repository.

## 🛠 Technologies

- Python 3
- Jupyter Notebook (VS Code)
- JSON
- Flask
- Requests
- python-dotenv
- OpenRouter API

## 📌 Notes

This repository is focused on learning and practice. More complete and complex projects are developed separately.

## 👨‍💻 Author

Developed by **Luan Marques** as part of the Python for Data Processing coursework.
