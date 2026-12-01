# Estudos de Banco de Dados — SQL Server

Repositório educacional de exercícios e práticas de banco de dados relacional com Microsoft SQL Server e Transact-SQL (T-SQL).

## Objetivo

Registrar atividades de aprendizado em criação e administração de bancos de dados, definição de tabelas, manipulação e consulta de registros e importação/exportação de arquivos CSV.

## Conteúdo

| Diretório | Finalidade |
| --- | --- |
| `CODIGOS_DDL-DML-DQL/` | Scripts de criação de bancos e tabelas, consultas, inserções, atualizações, exclusões e exercícios de administração. |
| `IMPORTACAO/` | Conjuntos CSV de exemplo da locadora: clientes, filmes, gêneros, pedidos e detalhes dos pedidos. |
| `EXPORTACAO/` | Exemplo de exportação CSV utilizado nas atividades. |

Os exercícios incluem exemplos nos contextos de locadora, logística e recursos humanos. São atividades independentes, não um sistema de produção nem um pipeline integrado.

## Tecnologias e conceitos

- Microsoft SQL Server e T-SQL.
- DDL, DML e DQL.
- Criação e manipulação de tabelas.
- Consultas com filtros e operações sobre registros.
- Importação e exportação de dados; conceitos de backup e administração.

## Como utilizar

1. Instale o SQL Server e utilize um cliente compatível, como SQL Server Management Studio (SSMS).
2. Clone o repositório.
3. Abra os scripts SQL individualmente e leia o conteúdo antes de executar.
4. Crie bancos de testes e ajuste nomes de bancos e caminhos de arquivos à sua instalação.
5. Importe os CSVs conforme o exercício correspondente.

**Atenção:** alguns scripts contêm caminhos locais e comandos administrativos ou de alteração/exclusão de dados. Não execute todos em sequência nem utilize bancos de produção. Os exemplos não foram validados como uma instalação automatizada.

## Dados e segurança

Segundo o autor, os dados de clientes e pedidos da locadora são fictícios e foram utilizados em um curso. Não representam uma base operacional de clientes. A licença de redistribuição do material didático deve ser confirmada antes de qualquer reutilização externa.

Somente os CSVs educacionais identificados são permitidos explicitamente pelo arquivo `.gitignore`. Novos conjuntos de dados devem ser revisados antes da publicação.

Backups, arquivos locais de banco, logs e credenciais devem ser mantidos fora do versionamento público. A existência de regras de exclusão não remove automaticamente arquivos já rastreados nem versões anteriores do histórico. A organização desses arquivos é uma etapa separada.

## Autor

Patrick Nascimento

- [GitHub](https://github.com/VisPatrick)
- [LinkedIn](https://www.linkedin.com/in/patrick-nascimento-b2960b236/)

Projeto de aprendizado, integrante do histórico de formação em bancos de dados.
