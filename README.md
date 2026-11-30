
# 🔎 CaseFiles — Criminal Investigation Database

Banco de dados relacional destinado ao gerenciamento de investigações criminais fictícias, desenvolvido como projeto acadêmico da disciplina de Banco de Dados I do curso de Bacharelado em Ciência da Computação do IFSULDEMINAS — Campus Muzambinho.

## 🎯 Objetivo

Desenvolver um banco de dados relacional que permita armazenar, organizar e consultar informações relacionadas a investigações criminais, aplicando conceitos de modelagem de dados, normalização e integridade referencial.

## 🌐 Minimundo

O CaseFiles representa um cenário fictício no qual uma instituição investigativa necessita de um sistema para organizar informações relacionadas a casos criminais, investigadores, pessoas envolvidas, evidências e depoimentos.

Os potenciais usuários do sistema são investigadores, delegados e escrivães, responsáveis pelo registro e pela consulta das informações relacionadas aos casos.

Cada caso possui um investigador responsável e pode apresentar diferentes situações, como:

- Aberto;
- Em investigação;
- Concluído;
- Arquivado.

Uma pessoa pode participar de diferentes casos, desempenhando papéis como vítima, suspeito, testemunha ou pessoa desaparecida.

## 🚀 Tecnologias utilizadas

- MySQL;
- MySQL Workbench;
- SQL;
- Modelagem Entidade-Relacionamento (MER);
- Diagrama Entidade-Relacionamento Estendido (EER);
- Data Definition Language (DDL);
- Data Manipulation Language (DML).

## 📋 Requisitos funcionais

Os requisitos funcionais representam as funcionalidades previstas para o sistema fictício.

| Código | Nome | Descrição |
|---|---|---|
| RF01 | Gerenciar pessoas | Cadastrar, consultar, atualizar e excluir pessoas. |
| RF02 | Gerenciar investigadores | Cadastrar, consultar, atualizar e excluir investigadores. |
| RF03 | Gerenciar casos criminais | Gerenciar casos, investigadores responsáveis, status e datas. |
| RF04 | Gerenciar evidências | Registrar e gerenciar evidências vinculadas aos casos. |
| RF05 | Gerenciar envolvimentos | Gerenciar os vínculos entre pessoas e casos criminais. |
| RF06 | Gerenciar depoimentos | Registrar e gerenciar depoimentos relacionados às investigações. |

## 📌 Principais regras de negócio

- Cada pessoa possui um identificador único.
- Quando informado, o CPF de uma pessoa deve ser único.
- Cada investigador possui um identificador e uma matrícula únicos.
- Cada caso possui exatamente um investigador responsável.
- Um investigador pode ser responsável por vários casos.
- Um caso pode possuir diversas evidências e depoimentos.
- Uma pessoa pode estar envolvida em diferentes casos.
- Um caso pode possuir diversas pessoas envolvidas.
- Cada depoimento está associado a um caso, uma pessoa e um investigador.
- A data de encerramento de um caso pode permanecer sem preenchimento enquanto a investigação estiver em andamento.

## 🗃️ Estrutura do banco de dados

O banco de dados `investigacao_criminal` é composto por seis entidades principais:

| Entidade | Descrição |
|---|---|
| Pessoa | Armazena nome, CPF e data de nascimento. |
| Investigador | Armazena nome, matrícula e cargo dos profissionais. |
| Caso | Armazena título, descrição, investigador responsável, status e datas. |
| Evidencia | Registra descrição, tipo, data e local de coleta das evidências. |
| Envolvimento | Relaciona pessoas aos casos, identificando o tipo de participação. |
| Depoimento | Armazena relatos, datas e vínculos com pessoas, investigadores e casos. |

## 🔗 Relacionamentos e cardinalidades

| Entidade de origem | Entidade de destino | Cardinalidade |
|---|---|---|
| Investigador | Caso | 1:N |
| Caso | Evidencia | 1:N |
| Caso | Envolvimento | 1:N |
| Pessoa | Envolvimento | 1:N |
| Caso | Pessoa | N:N |
| Caso | Depoimento | 1:N |
| Pessoa | Depoimento | 1:N |
| Investigador | Depoimento | 1:N |

O relacionamento N:N entre Pessoa e Caso é representado pela entidade associativa Envolvimento.

## 📊 Diagrama Entidade-Relacionamento

![Diagrama Entidade-Relacionamento](diagrama.png)

## 📈 Projeto em números

| Indicador | Quantidade |
|---|---:|
| Entidades | 6 |
| Chaves primárias | 6 |
| Chaves estrangeiras | 7 |
| Requisitos funcionais | 6 |
| Regras de negócio | 14 |
| Registros fictícios | 30 |
| Consultas SQL com WHERE | 6 |

## 🔍 Consultas implementadas

O script SQL disponibiliza consultas para:

- Identificar investigadores com cargo de delegado;
- Listar casos em investigação;
- Consultar evidências do tipo digital;
- Identificar pessoas envolvidas como vítimas;
- Consultar depoimentos relacionados a determinado caso;
- Filtrar pessoas pela data de nascimento.

## 📂 Arquivos do projeto

O projeto é composto pelos seguintes arquivos:

- Documento de Requisitos (`.pdf`);
- Modelo do banco de dados MySQL Workbench (`.mwb`);
- Script de criação, população e consulta do banco (`.sql`);
- Imagem do Diagrama Entidade-Relacionamento (`.png`);
- Documentação do repositório (`README.md`).

## ⚙️ Como executar

1. Clone ou baixe este repositório.
2. Abra o MySQL Workbench.
3. Conecte-se a um servidor MySQL.
4. Abra o arquivo SQL disponível no repositório.
5. Execute o script em um ambiente que ainda não possua o banco `investigacao_criminal`.
6. Utilize as consultas SQL disponíveis no script para visualizar e filtrar os registros.

## 📚 Conceitos aplicados

- Modelagem conceitual e relacional;
- Diagrama Entidade-Relacionamento;
- Chaves primárias (PK);
- Chaves estrangeiras (FK);
- Relacionamentos 1:N e N:N;
- Entidades associativas;
- Integridade referencial;
- Normalização de dados;
- Terceira Forma Normal (3FN);
- Restrições UNIQUE e NOT NULL;
- Comandos CREATE DATABASE e CREATE TABLE;
- Comandos INSERT e SELECT;
- Cláusula WHERE e operadores de comparação.

## 🎓 Contexto acadêmico

- **Instituição:** IFSULDEMINAS — Campus Muzambinho
- **Curso:** Bacharelado em Ciência da Computação
- **Disciplina:** Banco de Dados I
- **Professor:** João Marcelo Ribeiro
- **Autor:** Lucas Eduardo Mendes de Araújo
- **Ano:** 2026

## ⚠️ Aviso

Este projeto foi desenvolvido exclusivamente para fins acadêmicos e educacionais.

Todos os nomes, documentos, casos criminais, evidências, depoimentos e demais registros utilizados são fictícios.

O CaseFiles representa uma versão simplificada do processo de investigação criminal, sem vínculo com instituições policiais ou investigações reais.
