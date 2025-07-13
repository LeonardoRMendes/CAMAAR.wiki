# Funcionalidades implementadas na Sprint 2

---

### 1. Sistema de templates, formulários e respostas 

lorem ipsum...

### 2. Criação de gerenciamento de templates

#### Descrição:
Essa funcionalidade permite que administradores criem, editem, visualizem e removam templates de avaliação, compostos por uma ou mais questões. Esses templates são posteriormente utilizados para gerar formulários aplicados às turmas.

#### Funcionamento:
- O administrador acessa a área de gerenciamento de templates.
- Ele pode criar um novo template, fornecendo um nome e uma lista de questões.
- As questões podem ser marcadas como obrigatórias ou não.
- O sistema impede o cadastro de templates sem nome ou sem pelo menos uma questão.
- Templates podem ser editados ou excluídos, exceto se já tiverem sido utilizados.

#### Funcionalidades contempladas:
- Criação de template com nome e questões
- Edição de nome de template existente
- Exclusão de template não utilizado
- Mensagens de erro claras para situações inválidas
- Restrições de exclusão para templates vinculados a formulários

#### Cobertura de testes BDD:
- Criação de template com sucesso
- Tentativa de criar sem nome ou sem questões
- Edição e exclusão com regras específicas

Responsável: Carlos Eduardo Silva Almeida