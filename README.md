# sql-estudos-notebooklm
## Projeto DIO utilizando NotebookLM para aprendizagem ativa

# 📚 Caderno Temático — SQL do Zero ao Avançado utilizando NotebookLM

## 🎯 Contexto

Este projeto foi desenvolvido como parte do desafio prático da DIO utilizando o NotebookLM como ferramenta de aprendizagem ativa baseada em Inteligência Artificial.

O tema escolhido foi SQL (Structured Query Language), por ser uma das tecnologias mais utilizadas em análise de dados, Business Intelligence, engenharia de dados e desenvolvimento de sistemas.

O objetivo foi utilizar a IA não apenas para obter respostas, mas também para desenvolver pensamento crítico, testar diferentes estratégias de prompts e organizar o conhecimento de forma estruturada.

---

# 🚀 Objetivos de estudo

Os objetivos definidos para este estudo foram:

✅ Compreender o que é SQL

✅ Entender sua lógica de funcionamento

✅ Aprender sintaxe básica e avançada

✅ Entender tabelas e relacionamentos

✅ Compreender Primary Key e Foreign Key

✅ Aprender comandos estruturais e manipulação de dados

✅ Entender tipos de dados como VARCHAR

✅ Criar uma base de conhecimento reutilizável

---

# 📖 Curadoria de Fontes

As seguintes fontes abertas foram utilizadas e adicionadas ao NotebookLM:

### W3Schools SQL Tutorial

https://www.w3schools.com/sql/

Descrição:

Conteúdo introdutório com exemplos práticos.

---

### SQLBolt

https://sqlbolt.com/

Descrição:

Curso interativo para aprendizagem progressiva.

---

### PostgreSQL Documentation

https://www.postgresql.org/docs/

Descrição:

Documentação oficial técnica.

---

### Microsoft Learn

https://learn.microsoft.com/pt-br/training/

Descrição:

Cursos e conteúdos de aprendizagem aplicados.

---

### Oracle SQL Documentation

https://docs.oracle.com/

Descrição:

Referência técnica avançada.

---

# 🧠 Engenharia de Prompts e Cicatrizes

Durante os testes foram realizados diversos experimentos para melhorar a qualidade das respostas.

## Prompt 1

Pergunta:

"Me faça um resumo estruturado em linguagem simples fácil de entender e memorizar sobre SQL"

Objetivo:

Gerar uma visão geral resumida do assunto.

Resultado:

A IA gerou um resumo organizado contendo:

- Conceitos básicos
- Tabelas
- Chaves
- Sintaxe
- Manipulação de dados

Aprendizado:

Prompts detalhados geram respostas mais organizadas.

---

## Prompt 2

Pergunta:

"Explique SQL para uma pessoa iniciante utilizando exemplos do cotidiano e comparações com planilhas Excel"

Objetivo:

Transformar conceitos técnicos em linguagem simples.

Resultado:

A IA utilizou analogias com Excel para explicar:

- Tabelas
- Colunas
- Registros
- Banco de dados

Aprendizado:

Comparações práticas ajudam muito na compreensão.

---

## Prompt 3

Pergunta:

"Explique VARCHAR, quando utilizar, diferenças para CHAR e exemplos reais utilizados por empresas"

Resultado:

O sistema apresentou falha:

"O sistema não conseguiu responder"

Cicatriz encontrada:

Nem sempre prompts muito específicos retornam respostas imediatamente.

Solução aplicada:

Reformular o prompt ou dividir perguntas complexas em perguntas menores.

Aprendizado:

A engenharia de prompts exige testes e refinamento contínuo.

---

# 📷 Evidências dos testes realizados

## Resumo estruturado gerado

![Resumo SQL](images/resumo-sql.png)

---

## Explicação utilizando analogia com Excel

![Excel SQL](images/excel-sql.png)

---

## Erro identificado durante testes

![Erro NotebookLM](images/erro-notebooklm.png)

---

# 📘 Miniguia de Estudo

## O que é SQL

SQL (Structured Query Language) é uma linguagem utilizada para consultar, manipular e organizar dados dentro de bancos de dados relacionais.

---

## Principais comandos

### SELECT

Usado para consultar dados.

Exemplo:

SELECT nome
FROM clientes;

---

### WHERE

Utilizado para filtrar informações.

Exemplo:

SELECT *
FROM vendas
WHERE valor > 1000;

---

### INSERT

Adiciona novos registros.

Exemplo:

INSERT INTO clientes
VALUES(1,'Ana');

---

### UPDATE

Atualiza registros existentes.

Exemplo:

UPDATE clientes
SET nome='Ana Carolina'
WHERE id=1;

---

### DELETE

Remove informações.

Exemplo:

DELETE FROM clientes
WHERE id=1;

---

## Glossário

Banco de Dados:

Conjunto organizado de informações.

Tabela:

Estrutura onde dados são armazenados.

Registro:

Linha de uma tabela.

Campo:

Coluna da tabela.

Primary Key:

Identificador único.

Foreign Key:

Relacionamento entre tabelas.

VARCHAR:

Tipo de texto de tamanho variável.

CHAR:

Tipo de texto de tamanho fixo.

DDL:

Comandos estruturais.

DML:

Comandos de manipulação de dados.

DQL:

Comandos de consulta.

---

# 🔄 Prompts reutilizáveis

Prompt de revisão:

"Resuma este assunto em linguagem simples."

Prompt de aprofundamento:

"Explique este conceito utilizando exemplos reais de empresas."

Prompt para entrevistas:

"Quais perguntas podem ser feitas em entrevistas sobre este tema?"

Prompt para exercícios:

"Crie exercícios progressivos do básico ao avançado."

Prompt para aplicação prática:

"Como empresas utilizam este conceito no dia a dia?"

---

# 💡 Conclusão

O NotebookLM demonstrou potencial para apoiar processos de aprendizagem ativa, permitindo organizar informações, gerar resumos, testar diferentes estratégias de prompts e consolidar conhecimento.

Além do aprendizado técnico em SQL, o projeto permitiu desenvolver habilidades importantes relacionadas à pesquisa, curadoria de conteúdo, pensamento crítico e engenharia de prompts.
