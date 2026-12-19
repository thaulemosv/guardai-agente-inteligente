# GuardAI Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades

## Preparando o Ambiente

1. Instalação do **Hermes** no terminal integrado do **VS Code**.
2. Download do repositório base **DIO Agent** e abertura da pasta do projeto no VS Code.
3. Execução do `hermes` diretamente dentro da pasta do projeto para carregar o `AGENTS.md` e as configurações do agente.

## Etapa 1 - Teste com Código Vulnerável (`app.py`)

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

**Registro do código-fonte:** Para facilitar a visualização e consulta, a etapa realizada foi documentado por meio de capturas de tela, disponibilizadas na pasta `images/` deste repositório. Dessa forma, quem desejar conferir a implementação original poderá acessar as imagens.

## Análise com o Agente (AppSec) e Correção Segura

Para analisar o arquivo vulnerável, foi enviado o seguinte comando ao **DIO Agent** no Hermes:

> *Atue como um especialista em AppSec. Leia o arquivo `app.py` nesta pasta. Identifique se existe alguma vulnerabilidade crítica, explique como um atacante poderia explorá-la, cite a técnica correspondente no MITRE ATT&CK e reescreva o código corrigindo a falha de forma segura.*

O agente detectou a vulnerabilidade de **SQL Injection** e sugeriu a versão corrigida:

```python
import sqlite3

def fazer_login(usuario, senha):
    conexao = sqlite3.connect('banco_de_dados.db')
    try:
        cursor = conexao.cursor()
        cursor.execute(
            "SELECT 1 FROM usuarios WHERE usuario = ? AND senha = ? LIMIT 1",
            (usuario, senha),
        )
        resultado = cursor.fetchone()
    finally:
        conexao.close()

    if resultado:
        return "Acesso Permitido!"
    return "Acesso Negado!"
```

### O que mudou no código corrigido?

- **Consulta parametrizada (`?`):** em vez de juntar `usuario` e `senha` direto no texto da consulta, os `?` funcionam como espaços reservados e a tupla `(usuario, senha)` envia os valores separados para o SQLite. Assim, tudo o que for digitado é tratado apenas como dado (texto comum), nunca como comando SQL — bloqueando o SQL Injection.
- **`SELECT 1 ... LIMIT 1`:** em vez de buscar todos os dados do usuário (`SELECT *`), a consulta apenas checa se existe ao menos um registro válido, evitando expor informações desnecessárias.
- **`try ... finally`:** garante que `conexao.close()` sempre será executado para fechar o banco de dados com segurança, mesmo se ocorrer algum erro no meio da consulta.

**Registro do código-fonte:** Para facilitar a visualização e consulta, a etapa realizada foi documentado por meio de capturas de tela, disponibilizadas na pasta `images/` deste repositório. Dessa forma, quem desejar conferir a implementação original poderá acessar as imagens.

## Validação da Correção

Após atualizar o `app.py` com a consulta parametrizada, foi solicitada uma nova verificação ao agente com o seguinte comando:

> *O arquivo `app.py` foi atualizado. Faça uma nova varredura e me confirme se a vulnerabilidade de SQL Injection foi mitigada.*

O agente analisou novamente o código e confirmou que a vulnerabilidade de **SQL Injection** foi mitigada com sucesso.


## Etapa 2 — Criando uma Extensão de Segurança Personalizada

Para especializar o **DIO Agent** em cibersegurança, foi criada uma nova habilidade dentro da pasta `skills/`:

- `skills/vulnerability-analysis/`
  - `README.md`: documentação voltada para pessoas, explicando o propósito e o fluxo da skill.
  - `SKILL.md`: roteiro com as instruções e regras defensivas que o agente segue ao analisar vulnerabilidades. *(As capturas de tela com o conteúdo completo utilizado no `SKILL.md` estão organizadas na pasta `images/`.)*

### Estrutura do `README.md` da Skill

```markdown
# Vulnerability Analysis Skill

Skill responsável por ensinar análise de vulnerabilidades.

## Objetivo

Ajudar estudantes a entender:

- conceitos de segurança;
- identificação de riscos;
- impacto de vulnerabilidades;
- boas práticas de correção.

## Fluxo

1. Entender o cenário
2. Coletar informações
3. Explicar o risco
4. Apresentar melhorias
5. Ensinar prevenção
```

### Estrutura do `SKILL.md`

O arquivo `SKILL.md` contém as instruções completas que orientam o comportamento do agente durante a análise de vulnerabilidades (regras defensivas, coleta de contexto e formato da resposta).

Por conta da extensão do conteúdo, todo o código utilizado no `SKILL.md` está documentado em capturas de tela na pasta `images/`.


## Base de Conhecimento (`agent/knowledge/security-basics.md`)

Para dar fundamento teórico ao agente, foi criado o arquivo `agent/knowledge/security-basics.md` contendo conceitos essenciais de Segurança da Informação (vulnerabilidade, ameaça, risco, tríade CID e boas práticas defensivas):

```markdown
# Fundamentos de Segurança da Informação

## Vulnerabilidade

Uma vulnerabilidade é uma falha em um sistema, aplicação ou processo que pode permitir comportamentos indesejados.

## Ameaça

Uma ameaça representa algo que pode explorar uma vulnerabilidade.

## Risco

Risco é a combinação entre:

- probabilidade;
- impacto.

## Princípios de Segurança

### Confidencialidade

Garantir que apenas pessoas autorizadas tenham acesso.

### Integridade

Garantir que informações não sejam alteradas indevidamente.

### Disponibilidade

Garantir que sistemas continuem funcionando.

## Boas práticas

- manter sistemas atualizados;
- utilizar autenticação forte;
- aplicar menor privilégio;
- monitorar eventos;
- realizar backups;
- corrigir vulnerabilidades conhecidas.
```

## Atualização da Persona (`agent/persona.md`)

Em seguida, o arquivo `agent/persona.md` foi atualizado para incluir a especialização em segurança, definindo que o agente deve investigar o contexto antes de responder e priorizar boas práticas defensivas:

```markdown
# Especialização em Segurança

Além de mentor educacional, o agente possui conhecimento básico em Segurança da Informação.

Quando identificar perguntas relacionadas a segurança:

- assume postura de mentor;
- explica conceitos;
- faz perguntas antes de responder;
- orienta boas práticas defensivas.

O objetivo é formar profissionais capazes de pensar como analistas de segurança.
```

## Atualização do `AGENTS.md`

Para que o agente saiba quando ativar a nova habilidade de segurança, o arquivo `AGENTS.md` foi atualizado com a seção abaixo:

```markdown
## Security Skills

O agente possui habilidades relacionadas à segurança

- vulnerability-analysis

Utilize essa habilidade quando o usuário perguntar sobre:

- vulnerabilidades;
- riscos;
- falhas de segurança;
- boas práticas;
- análise defensiva.
```

## Validação Prática no Hermes

Após todas as alterações, o **DIO Agent** foi testado novamente no Hermes com o seguinte cenário:

> *"Quero analisar uma vulnerabilidade. Tenho um servidor Ubuntu exposto na internet. Não sei por onde começar."*

O objetivo desse teste foi verificar se o agente, em vez de entregar comandos prontos, assume a postura de mentor em segurança — fazendo perguntas para entender o contexto antes de orientar medidas defensivas. *(Os prints da resposta do agente também estão na pasta `images/`.)*

## Conclusão

Este projeto demonstrou na prática que é possível especializar um agente de Inteligência Artificial apenas com arquivos estruturados em Markdown (`AGENTS.md`, `persona.md`, base de conhecimento e `SKILL.md`), sem treinar nenhum modelo.

Ao longo do desafio, o **DIO Agent** evoluiu de um mentor geral de estudos para um assistente capaz de conduzir análises iniciais de segurança, identificar riscos (como SQL Injection no `app.py`) e incentivar o pensamento defensivo e boas práticas de proteção.
