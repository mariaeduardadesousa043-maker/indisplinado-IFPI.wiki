# 1. Escopo do Projeto

Este projeto tem como objetivo delimitar e descrever as características de um **Sistema de Gestão de Infrações Disciplinares** voltado para o Instituto Federal do Piauí (IFPI), Campus Angical do Piauí. O sistema visa sanar as dificuldades enfrentadas pelos docentes no processo de aplicação de advertências aos discentes,Atualmente, ao tentar exercer seu poder de gestão e controle da sala de aula, o professor enfrenta diversas **burocracias**, como excesso de formulários, falta de padronização e demora no registro e acompanhamento das infrações. O projeto propõe uma solução informatizada que torne esse processo mais ágil, organizado e transparente.

---

# 2. Introdução do Problema

## 2.1 Descrição do Problema

O problema central consiste na **dificuldade dos docentes em registrar, acompanhar e aplicar advertências disciplinares** aos alunos. O processo atual é majoritariamente manual ou descentralizado, o que gera retrabalho e falhas no controle das informações.

### O que o problema afeta

* Afeta diretamente os **docentes**, que perdem tempo com burocracias;
* Afeta os **alunos**, que muitas vezes não têm clareza sobre advertências aplicadas;
* Afeta a **coordenação**, que encontra dificuldades para acompanhar o histórico disciplinar.

### Impacto do Problema

* Atraso na aplicação de medidas disciplinares;
* Falta de histórico confiável das infrações;
* Sensação de impunidade e desorganização;
* Prejuízo ao ambiente acadêmico e à disciplina institucional.

### Possível Solução

Uma solução viável é o desenvolvimento de um **sistema informatizado** que permita:

* Registrar infrações de forma padronizada;
* Acompanhar o status das advertências;
* Garantir transparência e acesso às informações conforme o perfil do usuário.

## 2.2 Problemas a Serem Resolvidos

* Dificuldade no registro de infrações;
* Falta de controle do histórico disciplinar;
* Excesso de burocracia nos processos;
* Comunicação ineficiente entre docentes, coordenação e alunos.

---

# 3. Descrição das Partes Interessadas e dos Usuários

## 3.1 Resumo das Partes Interessadas

| Nome        | Descrição                  | Função                              |
| ----------- | -------------------------- | ----------------------------------- |
| Docentes    | Professores da instituição | Registrar infrações disciplinares   |
| Coordenação | Coordenação pedagógica     | Analisar e aplicar penalidades      |
| Direção     | Gestão do campus           | Acompanhar relatórios e indicadores |

## 3.2 Resumo dos Usuários

| Nome          | Descrição                                                     |
| ------------- | ------------------------------------------------------------- |
| Alunos        | Ter acesso às infrações disciplinares registradas em seu nome |
| Professores   | Registrar e acompanhar infrações                              |
| Coordenadores | Avaliar e concluir processos disciplinares                    |

---

# 4. Visão Geral do Produto

## 4.1 Perspectiva do Produto

O sistema será uma aplicação web institucional, integrada ao ambiente acadêmico do IFPI, acessível conforme o perfil do usuário (docente, aluno ou coordenação).

## 4.2 Resumo dos Recursos

* Cadastro de usuários;
* Registro de infrações disciplinares;
* Acompanhamento do status das advertências;
* Consulta ao histórico disciplinar;
* Emissão de relatórios.

---

# 5. Recursos do Produto (Funcionalidades)

| Recurso                 | Descrição                                             |
| ----------------------- | ----------------------------------------------------- |
| Registro de Infração    | Permite ao docente registrar uma infração disciplinar |
| Consulta de Infrações   | Permite visualizar infrações registradas              |
| Aplicação de Penalidade | Permite à coordenação aplicar advertências            |
| Relatórios              | Geração de relatórios disciplinares                   |

---

# 6. Casos de Uso

## 6.1 Diagrama de Casos de Uso

Representa graficamente as interações entre usuários e o sistema, evidenciando as principais funcionalidades.

## 6.2 Fluxo de Casos de Uso

1. O docente registra uma infração;
2. A coordenação analisa o registro;
3. Uma penalidade pode ser aplicada;
4. O aluno visualiza a infração e a penalidade.

---

# 7. Restrições

## 7.1 Restrições de Design

* Interface simples e intuitiva;
* Compatibilidade com navegadores modernos.

## 7.2 Restrições de Segurança

* Controle de acesso por perfil de usuário;
* Proteção de dados sensíveis;
* Autenticação obrigatória.

## 7.3 Restrições de Metodologia (Processos e Ferramentas)

* Desenvolvimento incremental;
* Uso de ferramentas gratuitas ou institucionais;
* Adoção de boas práticas de engenharia de software.
