🇧🇷 Português | 🇺🇸 [English](README.md)

# 📊 Python para Processamento de Dados

Este repositório reúne os trabalhos e exercícios desenvolvidos durante a disciplina **Python para Processamento de Dados** (Engenharia de Software — Instituto Infnet), com foco em construir uma base sólida em manipulação de dados, programação defensiva, serviços web locais e integração com APIs usando Python.

## 🎯 Objetivo

O objetivo deste repositório é documentar minha evolução no uso de Python aplicado a problemas de dados, com foco em:

- Manipulação e normalização de dados
- Resolução lógica de problemas
- Organização de código e separação de responsabilidades
- Aplicação prática dos conceitos em cenários próximos do mundo real

## 📚 Tópicos Abordados

Ao longo da disciplina, foram trabalhados:

- Strings, listas, tuplas, dicionários e conjuntos (`set`)
- *List comprehensions* e expressões condicionais
- Manipulação de arquivos (`.txt` e `.json`)
- Limpeza, deduplicação e pivotagem de dados
- Tratamento de erros (`try` / `except` / `else` / `finally`)
- Serviços web locais e rotas com **Flask**
- Requisições HTTP com **`requests`**
- Integração com API externa de IA (**OpenRouter API**)
- Gerenciamento de variáveis de ambiente com **`python-dotenv`** (`.env` / `.env.example`)

## 📂 Estrutura do Repositório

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

- [`assignment-01`](assignment-01/) → Fundamentos de Python para Processamento de Dados
- [`assignment-02`](assignment-02/) → Processamento Intermediário de Dados com Python
- [`assignment-03`](assignment-03/) → Conjuntos, Arquivos e Processamento de JSON com Python
- [`assignment-04`](assignment-04/) → Estruturas de Dados, Tratamento de Erros e Serviços Web com Python

## ⚙️ Como Executar Localmente

Para rodar os notebooks localmente (especialmente o `assignment-04`, que utiliza Flask, `requests` e `python-dotenv`):

1. Clone este repositório e ative um ambiente virtual Python (`.venv`).
2. Instale as dependências a partir da raiz do repositório:
   ```bash
   pip install -r requirements.txt
   ```
3. Para o **Assignment 04 — Exercício 16**, copie `.env.example` para `.env` (na raiz do repositório) e adicione a sua própria chave de API do [OpenRouter](https://openrouter.ai/keys):
   ```env
   OPENROUTER_API_KEY=sua_chave_aqui
   ```

## 🚀 Progresso

Os quatro trabalhos da disciplina estão concluídos e documentados neste repositório.

## 🛠 Tecnologias

- Python 3
- Jupyter Notebook (VS Code)
- JSON
- Flask
- Requests
- python-dotenv
- OpenRouter API

## 📌 Observações

Este repositório tem foco em aprendizado e prática. Projetos mais completos e complexos são desenvolvidos separadamente.

## 👨‍💻 Autor

Desenvolvido por **Luan Marques** como parte da disciplina Python para Processamento de Dados.
