## Configurações do servidor educacional
simular um ambiente real de simulação
```mermaid
graph LR
A[Cliente]<--<b>Dados-->B[servidor]
```
---
**objetivos**:
- Experiencia real de mercado;
- Administração de recursos;
- Experiencia em servidores Linux

## Servidor de Arquivos
Servidor educacional de arquivos, assim não dependendo da rede externa.

```mermaid
graph TD
A[Servidor Senai
\\10.87.36.10]
--arquivos-->B[computador]
```
## Servidor de desenvolvimento
Cada aluno recebe o seu proprio acesso, cada máquina, possui um endereço de ip diferente

|recurso|configuração|
|-------|------------|
|CPU|2 cores|
|RAM|512 MB|
|DISCO|6 GB|
|Sistema Operacional|Ubunto 26.04 LTS|
|acesso|ssh (Secure Shell)|

dados de acesso:
|campo|valor|
|-----|-----|
|IP do container|192.168.10.42|
|Usuário|root|

comando para visualizar o uso de recursos:
```bash
htop
```

comando para alteração de senha:
```bash
passwd
```

---

## Banco de dados
 - dados: informações isoladas que não dizem muita coisa. Exemplo: platini, futebol, chuteira

- informação: o platini comprou uma chuteira para jogar futebol

- conhecimento: O que podemos extrair à partir das informações

```mermaid
graph LR
A[dado: chuteira] --> B[processamento] --> C[informação: o cliente precisa de uma chuteira]
```
---
O fluxo normal de um banco de dados representado a seguir:
```mermaid
graph LR
    A[usuário]-->B[Aplicação]-->C[(Banco de Dados)]
```

> por qual razão, as empresas não salvam os dados em arquivos comuns?

```mermaid
graph TD
A[Guardar dados] --> B[Banco de Dados]
A[Guardar dados] --> C[Arquivos/Planilhas]
B-->B1[Vários usuários ao mesmo tempo]
B-->B2[Backup e sincronização]
B-->B3[Consultas otimizadas e rápidas]
C-->C1[Um arquivo por vez]
C-->C2[Backup ineficiente]
```
---

## SGBD
### Sistema Gerenciador de Banco de Dados
- Postgresql (OpenSource)
- Mysql (Oracle)
- MySql (Microsoft)
- Oracle DB (Oracle)
- SQLite (OpenSource)

> POSTGRESQL: SGBD OpenSource e muito completo

primeiro, começamos atualizando os pacotes:
```bash
sudo apt update && upgrade
```

Para instalação do Postgresql:
```bash
sudo apt install -y postgresql
```