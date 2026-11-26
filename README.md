## *Projeto desenvolvido utilizando Python e MongoDB*

### Especificações
- python 3.12
- mongoDB

### Manual do usuário
1. Criar uma conta gratuita em https://www.mongodb.com.
2. Criar um **cluster** e uma **base de dados**.
3. Adicionar as collections: `compradores`, `compras`, `produtos` e `vendedores`.
4. Obter a sua **connection string**.
5. Gerar o arquivo *.env*: `cp .env.example .env`.
6. Preencher no arquivo *.env* as variáveis `MONGO_URI` e `MONGO_DATABASE`.
7. Criar e ativar o ambiente virtual: `python3 -m venv .venv` -> `source python3 .venv/bin/activate` (linux).
7. Instalar as bibliotecas necessárias: `pip install -r requirements.txt`.
8. Iniciar a aplicação: `cd src` -> `python3 main.py`.