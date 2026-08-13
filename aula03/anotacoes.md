## Aula 03
Para apagar um banco de dados, utilizamos o comando:

```sql
DROP DATABASE cidades;
```
> não esquecer do ;

---

**Modelagem do Banco de Bados**

```mermaid
erDiagram
PRODUTOS{
    int id PK "Gerado automaticamente"
    varchar nome "Nome do produto"
    numeric valor "Preço do produto em R$"
    int estoque "Irá armazenar a quantidade de produtos no estoque"
}
```

Após modelar iremos executar as etapas de criação e inserção de dados

---

Para criar a primeira tabela, usamos os comandos:
```sql
CREATE TABLE produtos(
    id  INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nome  VARCHAR(100) NOT NULL,
    valor NUMERIC(10,2) NOT NULL,
    estoque INT NOT NULL DEFAULT 0
);
```

---

Para consultar todos os elementos da tabela, usa-se o comando:
```sql
SELECT * FROM produtos;
```

---

Para inserir dados na tabela, usamos o comando:
```sql
INSERT INTO produtos(nome,valor,estoque)
VALUES('Caneta','1.50','100');
```

Atividade Prática - primeiro banco de dados:

> criando banco cidades:
![alt text](image.png)

> criação da tabela maioresCidades:
![alt text](image-1.png)

> visualização e confirmação da tabela:
![alt text](image-2.png)

> criação das colunas:
![alt text](image-3.png)
Japão na verdade possui 38,7 milhões

![alt text](image-4.png)
![alt text](<Captura de tela 2026-08-13 104846.png>)
São paulo não está na imagem pois esqueci de coloca-lo neste momento, foi adicionado posteriormente ao fim da tabela

>visualização final da tabela:
![alt text](image-5.png)

>codigo e tabelas completas:
![alt text](image-6.png)