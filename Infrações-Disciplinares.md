# 1. Visão Geral

O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações acadêmicas. A estrutura utiliza **herança (generalização)** para agrupar papéis de usuários e **associações** para conectar as diferentes partes do fluxo, desde o registro da infração até sua análise, aplicação de penalidades e conclusão.

# 2. Diagrama de Classes

O diagrama de classes (UML) representa visualmente as entidades, seus atributos, métodos essenciais e relacionamentos. Ele evidencia a generalização da classe **Pessoa** e as associações entre **Aluno**, **Infração**, **Registro de Infração** e **Penalidade**.

# 3. Catálogo de Classes

A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

| Classe               | Descrição                                                                       | Atributos Principais             |
| -------------------- | ------------------------------------------------------------------------------- | -------------------------------- |
| **Pessoa**           | Superclasse abstrata que representa qualquer pessoa que interage com o sistema. | nome, email, telefone, cpf       |
| **Aluno**            | Subclasse de Pessoa. Representa o estudante que cometeu a infração.             | matricula, turma                 |
| **Professor**        | Subclasse de Pessoa. Responsável por registrar infrações.                       | siape, departamento              |
| **Coordenador**      | Subclasse de Pessoa. Responsável por analisar infrações e aplicar penalidades.  | setor                            |
| **Infracao**         | Representa o tipo de infração cometida.                                         | idInfracao, descricao, gravidade |
| **RegistroInfracao** | Representa o registro formal de uma infração cometida por um aluno.             | idRegistro, dataRegistro, status |
| **Penalidade**       | Representa a penalidade aplicada ao aluno.                                      | idPenalidade, tipo, descricao    |

# 4. Dicionário de Dados

Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

## Classe: Pessoa

| Atributo | Tipo        | Descrição                        | Regras/Restrições  |
| -------- | ----------- | -------------------------------- | ------------------ |
| nome     | String(100) | Nome completo da pessoa.         | Obrigatório        |
| email    | String(100) | Email para login e notificações. | Obrigatório, Único |
| telefone | String(20)  | Telefone para contato.           | Opcional           |
| cpf      | String(14)  | CPF da pessoa.                   | Obrigatório, Único |

## Classe: Aluno

| Atributo  | Tipo       | Descrição                      | Regras/Restrições |
| --------- | ---------- | ------------------------------ | ----------------- |
| matricula | String(50) | Matrícula única do aluno.      | Chave Primária    |
| turma     | String(20) | Turma à qual o aluno pertence. | Obrigatório       |

## Classe: Professor

| Atributo     | Tipo       | Descrição                             | Regras/Restrições |
| ------------ | ---------- | ------------------------------------- | ----------------- |
| siape        | String(20) | Identificação funcional do professor. | Chave Primária    |
| departamento | String(50) | Departamento do professor.            | Obrigatório       |

## Classe: Coordenador

| Atributo | Tipo       | Descrição                        | Regras/Restrições |
| -------- | ---------- | -------------------------------- | ----------------- |
| setor    | String(50) | Setor de atuação do coordenador. | Obrigatório       |

## Classe: Infracao

| Atributo   | Tipo                     | Descrição                      | Regras/Restrições |
| ---------- | ------------------------ | ------------------------------ | ----------------- |
| idInfracao | Integer                  | Identificador da infração.     | Chave Primária    |
| descricao  | String(255)              | Descrição da infração.         | Obrigatório       |
| gravidade  | Enum(Baixa, Média, Alta) | Grau de gravidade da infração. | Obrigatório       |

## Classe: RegistroInfracao

| Atributo     | Tipo                                | Descrição                              | Regras/Restrições |
| ------------ | ----------------------------------- | -------------------------------------- | ----------------- |
| idRegistro   | Integer                             | Identificador do registro.             | Chave Primária    |
| dataRegistro | Date                                | Data em que a infração foi registrada. | Obrigatório       |
| status       | Enum(Aberta, Em Análise, Concluída) | Situação do registro.                  | Obrigatório       |

## Classe: Penalidade

| Atributo     | Tipo        | Descrição                    | Regras/Restrições |
| ------------ | ----------- | ---------------------------- | ----------------- |
| idPenalidade | Integer     | Identificador da penalidade. | Chave Primária    |
| tipo         | String(50)  | Tipo de penalidade aplicada. | Obrigatório       |
| descricao    | String(255) | Detalhes da penalidade.      | Obrigatório       |

# 5. Relacionamentos Principais

* **Pessoa** é generalização de **Aluno**, **Professor** e **Coordenador**.
* **Aluno** pode possuir um ou mais **RegistroInfracao**.
* **RegistroInfracao** está associado a uma **Infracao**.
* **RegistroInfracao** pode gerar zero ou uma **Penalidade**.
* **Professor** registra infrações e **Coordenador** analisa e conclui o processo.
