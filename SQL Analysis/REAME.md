# 🧾 Projeto SQL — Análise de Livros e Avaliações

O objetivo deste projeto é extrair insights que apoiem decisões de produto a partir de um  banco de dados de um serviço concorrente com informações sobre livros, autores, editoras, avaliações e reviews

---

## 🎯 Objetivos do Estudo
- Contar quantos livros foram publicados depois de 01-01-2000.
- Calcular o número de avaliações e a classificação média por livro.
- Identificar a editora com mais livros com **mais de 50 páginas** (para excluir brochuras).
- Encontrar o autor com a **maior média de classificação**, considerando apenas autores cujos livros tenham **pelo menos 50 avaliações**.
- Calcular a média do número de avaliações entre usuários que avaliaram **mais de 50 livros**.

---

## 🗂️ Estrutura do Banco de Dados (tabelas)
As tabelas fornecidas:

- **books**
  - `book_id`, `author_id`, `title`, `num_pages`, `publication_date`, `publisher_id`

- **authors**
  - `author_id`, `author`

- **publishers**
  - `publisher_id`, `publisher`

- **ratings**
  - `rating_id`, `book_id`, `username`, `rating`

- **reviews**
  - `review_id`, `book_id`, `username`, `text`

---

## 🛠️ Ferramentas 
- Ambiente SQL Postgres  
- Arquivo final: Notebook (.ipynb) contendo consultas, saídas e conclusões

---