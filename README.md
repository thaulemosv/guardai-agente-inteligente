# GuardAI-Agente-Inteligente

## Preparando o Ambiente

1. Instalação do **Hermes** no terminal integrado do **VS Code**.
2. Download do repositório base **DIO Agent** e abertura da pasta do projeto no VS Code.
3. Execução do `hermes` diretamente dentro da pasta do projeto para carregar o `AGENTS.md` e as configurações do agente.

## Teste com Código Vulnerável (`app.py`)

Para simular um cenário real de falha em aplicação, foi criado o arquivo `app.py` com uma função simples de login:

```python
import sqlite3

def fazer_login(usuario, senha):
    conexao = sqlite3.connect('banco_de_dados.db')
    cursor = conexao.cursor()
    
    query = f"SELECT * FROM usuarios WHERE usuario = '{usuario}' AND senha = '{senha}'"
    
    cursor.execute(query)
    resultado = cursor.fetchone()
    conexao.close()

    if resultado:
        return "Acesso Permitido!"
    else:
        return "Acesso Negado!"
```

### O que esse código faz e onde está a falha?

- A função `fazer_login` conecta ao banco de dados SQLite (`banco_de_dados.db`), monta uma consulta SQL para buscar um usuário com aquela senha e retorna `"Acesso Permitido!"` se encontrar algum registro, ou `"Acesso Negado!"` caso contrário.
- **Vulnerabilidade (SQL Injection):** na linha `query = f"SELECT ..."`, o código junta diretamente o texto digitado em `usuario` e `senha` dentro do comando SQL. Como não há separação entre o comando e os dados, uma pessoa mal-intencionada pode digitar trechos de código SQL no campo de login para alterar a lógica da consulta e tentar entrar sem saber a senha correta.
