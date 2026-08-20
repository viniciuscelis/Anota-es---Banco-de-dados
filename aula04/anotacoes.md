## Update e Delete

Sempre use o SELECT para ter certeza que está apagando ou fazendo o update corretamente, use SELECT com WHERE para escolher algo espécifico
```sql
SELECT * FROM produtoss WHERE id=1
```

```sql
UPDATE produtos
SET valor = 6
WHERE id=1
```

```sql
DELETE FROM produtos WHERE id=4
```

> Atividade criação de streaming

- criação do banco de dados:

![alt text](image.png)
![alt text](image-1.png)

- criação das tabelas(nome,duracao e nota):
![alt text](image-3.png)

- inserindo 20 dados:
![alt text](image-2.png)

- alteração de 5 notas:
![alt text](image-4.png)
os filmes não aparecem com a nota alterado pois o SELECT está acima das alterações

- remoção de 5 filmes:
![alt text](image-5.png)

- visão final da tabela:
![alt text](image-6.png)