# Aula 05

## Parte 01
criação e inserção de dados, realizando algumas consultas avançadas

```sql
CREATE TABLE produtos(
    id SERIAL PRIMARY KEY,
    nome VARCHAR(60) NOT NULL,
    valor DECIMAL(10,2) NOT NULL,
    categorial VARCHAR(30) NOT NULL,
    estoque INTEGER NOT NULL
);
```

---
## Em uma base de dados muito grande, é interessante filtrar registros

### Para consultar uma quantidade específica de produtos
```sql
SELECT * FROM produtos LIMIT 5;
```

### Para consultar produtos em colunas específicas:
```sql
SELECT nome,valor,categorial FROM produtos;
```

### Para consultar as diferentes categorias
```sql
SELECT DISTINCT categorial from produtos ORDER BY categorial;
```

## Parte 02
Filtro de dados


### Para filtrar produtos por categoria
```sql
SELECT nome,estoque from produtos WHERE categorial = 'Redes';
```

### Para filtrar produtos por valor
```sql
SELECT nome,estoque from produtos WHERE valor > 1000;
```

### Para filtrar entre faixas de valores
```sql
SELECT nome,estoque from produtos WHERE valor BETWEEN 100 AND 500;
```

### Para filtrar por trecho de texto
```sql
SELECT nome,estoque from produtos WHERE nome LIKE 'Monitor%';
```
ou
```sql
SELECT nome,estoque from produtos WHERE nome ILIKE 'Monitor%';
```
ILIKE ignora letras maiúsculas

---

## Atividade prática - Análise de Dados (Livraria)
> criação do banco de dados:

![alt text](image.png)

> criação da tabela:

![alt text](image-1.png)

> inserção dos dados na tabela

![alt text](image-2.png)

> exibindo os 10 primeiros dados da tabela

![alt text](image-3.png)

> exibindo apenas as colunas titúlo, autor e preço de todos os livros

![alt text](image-4.png)

> listando os generos distintos na base em ordem alfabética

![alt text](image-5.png)

> descobrindo quantos autores tem na lista

![alt text](image-6.png)

> listando os 5 livros mais caros

![alt text](image-7.png)

> listando os 5 livros com menor estoque

![alt text](image-8.png)

> listando título e estoque de todos os livros do gênero técnico

![alt text](image-9.png)

> listando título e preço de todos os livros que custam mais de R$200

![alt text](image-10.png)

> listando título e preço dos livros cujo preço está entre R$40 e R$70

![alt text](image-11.png)

> listando livros com estoque abaixo de 5 unidades

![alt text](image-12.png)

> listando os livros publicados antes de 1900, ordenados do mais antigo para o mais recente

![alt text](image-13.png)

> listando título, ano e gênero dos livros publicados entre 2010 e 2020

![alt text](image-14.png)