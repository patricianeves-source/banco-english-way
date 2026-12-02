# English Way – Banco de Dados

## Sobre o projeto

O English Way é um projeto acadêmico de banco de dados relacional desenvolvido para simular o gerenciamento de uma escola de idiomas.

O objetivo é organizar e facilitar o controle das informações da instituição, incluindo alunos, professores, cursos, níveis de inglês, salas, turmas, matrículas e pagamentos.

O banco de dados foi desenvolvido utilizando MySQL, com tabelas relacionadas por meio de chaves primárias e estrangeiras.

## Objetivos

- Organizar os dados dos alunos e professores.
- Cadastrar cursos e níveis de inglês.
- Controlar as turmas, salas e horários das aulas.
- Registrar as matrículas dos alunos.
- Acompanhar os pagamentos e vencimentos.
- Facilitar consultas e relatórios administrativos.

## Estrutura do banco de dados

O banco de dados `curso_ingles` possui 12 tabelas:

| Tabela | Descrição |
|---|---|
| cidade | Cadastro de cidades e estados |
| aluno | Dados dos alunos |
| telefone_aluno | Telefones dos alunos |
| professor | Dados dos professores |
| certificacao_professor | Certificações dos professores |
| disponibilidade_professor | Dias disponíveis dos professores |
| nivel | Níveis de inglês |
| curso | Cursos oferecidos |
| sala | Salas de aula e capacidades |
| turma | Informações das turmas e horários |
| matricula | Matrículas dos alunos |
| pagamento | Registros de pagamentos |

## Tecnologias utilizadas

- MySQL
- SQL
- MySQL Workbench
- GitHub

## Modelagem e normalização

O projeto utiliza relacionamentos entre as tabelas para manter os dados organizados e evitar repetições desnecessárias.

Também foram consideradas as quatro Formas Normais:

- 1FN – Primeira Forma Normal;
- 2FN – Segunda Forma Normal;
- 3FN – Terceira Forma Normal;
- 4FN – Quarta Forma Normal.

## Consultas SQL

O projeto conta com consultas SQL para visualizar informações dos alunos, professores, cursos, turmas, matrículas e pagamentos, utilizando recursos como:

- SELECT;
- WHERE;
- LIKE;
- INNER JOIN;
- GROUP BY;
- ORDER BY;
- BETWEEN;
- COUNT;
- SUM.

## Considerações finais

O desenvolvimento deste projeto permitiu aplicar conceitos de banco de dados relacionais, criação de tabelas, relacionamentos, inserção de dados e consultas SQL.

A proposta é demonstrar como um banco de dados pode contribuir para a organização e o gerenciamento das atividades de uma escola de idiomas.
