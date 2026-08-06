## Aula 02
Para verificar o status e demais informações do banco de dados, utilizamos os comando:

```bash
pg_lsclusters
```

---

Para acesso, via root, sem senha (SOCKET LOCAL), utilizamos o comando:
```bash
sudo -u postgres psql
```
>Com esse comando, não preciso mostrar quem meu usuário é, o Linux já faz a autenticação

---

>`\q` retorna ao usuário anterior (/quit)

para alteração de senha do usuário Postgres, utilizaremos o comando:
```sql
ALTER USER postgres PASSWORD 'SENHA';
```
> sempre que for SQL: Escrevemos a programação em maiúsculo

Após alteração de senha, o acesso, via localhost (SOCKET EXTERNO), é feito através do comando:

> `sudo psql -h 127.0.0.1 -U postgres`<br> Este IP é o localhost, e o "U" é maiúsculo


Configurações iniciais do POSTGRES:
- Para habilitar conexões externas, de outros IPs, foi necessário as seguintes etapas:
1. Navegar até a pasta do POSTGRESQL(`/etc/postgres/18/main/`).
2. Editar o arquivo `postgresql.conf` através do outro comando:
```bash
sudo nano postgresql.conf
```
3. Editar a linha listen_adresses = '*'; (significa todos)

4. Editar o arquivo pg_hba.conf

5. Nas últimas, linhas adicionamos as seguintes configurações:

>`host all all 0.0.0.0/24 scram-sha-256` <br>
`host all all 10.87.47.0/24 scram-sha-256`
![alt text](image.png)

---

**Crição do primeiro Banco de Dados**
```mermaid
graph TD
A[(Banco de Dados)]
```

Para criar o Banco de Dados, utilizamos o comando:
```sql
CREATE DATABASE cidades;
```

Para verificar os bancos existentes:
```sql
\l
```

---

> Para entrar no banco de dados pelo vscode:
>1. Na extensão do postgresql, clique na cruz
>2. Coloque na caixa o ID do servidor
>3. Coloque o nome do usuário do postgre (neste caso postgre), depois coloque a senha
>4. Coloque a porta do Postgre (padrão: 5432)
>5. Use secure connection se for local, e Standard caso seja externo
> 6. Selecione o banco de dados no qual você quer entrar