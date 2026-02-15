# 1. Escopo do Projeto

Este projeto tem como objetivo delimitar e descrever as características de um **Sistema de Gestão de Infrações Disciplinares** voltado para o Instituto Federal do Piauí (IFPI), Campus Angical do Piauí. O sistema visa [text](url)as dificuldades enfrentadas pelos docentes no processo de aplicação de advertências aos discentes,Atualmente, ao tentar exercer seu poder de gestão e controle da sala de aula, o professor enfrenta diversas **burocracias**, como excesso de formulários, falta de padronização e demora no registro e acompanhamento das infrações. O projeto propõe uma solução informatizada que torne esse processo mais ágil, organizado e transparente.

---
# 2. Introdução do Problema

| **O problema é**            | Os professores têm dificuldades em aplicar advertências aos alunos devido à burocracia e complicação do processo.                                                         |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **O que afeta**             | Afeta diretamente os professores e os alunos. Os professores não conseguem agir rapidamente quando necessário, e os alunos podem não entender a seriedade da advertência. |
| **Quem afeta**              | Afeta professores e alunos do IFPI Campus Angical, mas também pode impactar toda a comunidade escolar.                                                                    |
| **O impacto do problema é** | O impacto é que a disciplina nas salas de aula se torna mais difícil, já que o processo é lento e complicado. Isso prejudica o ambiente de aprendizado.                   |
| **Uma solução seria**       | Criar um sistema digital simples onde os professores podem registrar advertências de forma rápida e sem burocracia.                                                       |

# 2.1 Introdução do Problema

Atualmente, os professores do IFPI Campus Angical enfrentam um problema sério: a dificuldade em aplicar advertências aos alunos. O processo de aplicação de advertências é demorado e cheio de etapas burocráticas. Isso faz com que os professores percam tempo e não consigam agir de maneira rápida e eficiente quando um aluno se comporta mal. O objetivo desse projeto é facilitar esse processo, criando uma ferramenta digital simples.

# 2.2 Problemas a Serem Resolvidos

| **Problema**                              | **Descrição**                                                                                                                 |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Burocracia excessiva**                  | O processo para aplicar uma advertência é muito longo, com muitas etapas, o que torna tudo mais lento.                        |
| **Dificuldade no controle de disciplina** | A falta de uma forma rápida de registrar advertências dificulta o controle do comportamento dos alunos.                       |
| **Ambiente desorganizado**                | Quando os professores não conseguem aplicar advertências de maneira eficiente, o ambiente da sala de aula fica desorganizado. |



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

# 6. Restrições
# 6.1 Restrições de Design

O sistema precisa ser fácil de usar e funcionar bem em diferentes dispositivos (computadores, celulares e tablets).

A interface precisa ser simples e clara, para que os professores não encontrem dificuldades para registrar advertências.

# 6.2 Restrições de Segurança

O sistema deve garantir a segurança dos dados dos alunos e professores, protegendo informações pessoais e evitando acessos não autorizados.

Os usuários (professores e alunos) só poderão acessar o sistema com login e senha, garantindo que apenas as pessoas autorizadas possam fazer uso da plataforma.

# 6.2 Restrições de Segurança
Os dados das advertências e do comportamento dos alunos devem ser protegidos e não podem ser alterados sem a devida autorização.

O sistema deve usar métodos de autenticação seguros, como senhas fortes e, se necessário, autenticação em dois fatores para garantir a segurança das informações.
 
# 6.3 Restrições de Metodologia (Processos e Ferramentas)

A metodologia ágil será usada para desenvolver o sistema, permitindo que ele seja criado e melhorado de forma rápida e eficiente.

O sistema será construído com ferramentas compatíveis com a infraestrutura tecnológica já existente no IFPI.

# 7. Restrições
# 7.1 Restrições de Design

A interface do sistema deve ser simples e intuitiva, facilitando a navegação para todos os usuários, desde os professores até os alunos e a coordenação.

O sistema deve ser compatível com navegadores modernos, como Google Chrome, Mozilla Firefox e Microsoft Edge, garantindo acessibilidade e funcionalidade em diferentes plataformas.

# 7.2 Restrições de Segurança

O sistema terá controle de acesso baseado no perfil de usuário (docente, aluno, coordenação), garantindo que cada um tenha acesso apenas às funcionalidades relevantes para sua função.

Todos os dados sensíveis (como informações pessoais dos alunos) devem ser protegidos de forma segura, com criptografia adequada.

Autenticação obrigatória: Usuários precisam realizar login para acessar o sistema, com uso de login e senha para garantir que somente pessoas autorizadas possam acessar informações confidenciais.

# 7.3 Restrições de Metodologia (Processos e Ferramentas)

O desenvolvimento do sistema seguirá uma metodologia incremental, onde as funcionalidades serão entregues em etapas, permitindo ajustes ao longo do processo.

O uso de ferramentas gratuitas ou institucionais será priorizado, aproveitando as soluções já disponíveis no IFPI e evitando custos extras.

A equipe de desenvolvimento adota boas práticas de engenharia de software, como testes contínuos, revisões de código e documentação, para garantir que o sistema seja confiável e de fácil manutenção.



