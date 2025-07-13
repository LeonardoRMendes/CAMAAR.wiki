# Funcionalidades implementadas na Sprint 2

---

### 1. Sistema de Templates, Formulários e Respostas

Responsáveis: Carlos Eduardo Silva Almeida, Leonardo R Mendes

#### Descrição:
Permite que administradores apliquem templates a turmas, gerando formulários e avaliações individuais. Participantes respondem às avaliações, que são validadas e registradas.

#### Funcionalidades implementadas:
- Geração de formulários a partir de templates e turmas
- Criação de avaliações pendentes para cada aluno
- Resposta de avaliações com validação de campos obrigatórios
- Atualização de status da avaliação para concluída após envio
- Exibição de mensagens de erro e sucesso
- Renderização de questões do tipo texto e múltipla escolha

---

### 2. Criação e Gerenciamento de Templates

Responsável: Carlos Eduardo Silva Almeida

#### Descrição:
Essa funcionalidade permite que administradores criem, editem, visualizem e removam templates de avaliação, compostos por uma ou mais questões. Esses templates são posteriormente utilizados para gerar formulários aplicados às turmas.

#### Funcionalidades implementadas:
- Criação de template com nome e questões
- Edição de nome de template existente
- Exclusão de template não utilizado
- Mensagens de erro claras para situações inválidas
- Restrições de exclusão para templates vinculados a formulários

---

### 3. Resolução de Avaliações

Responsáveis: Carlos Eduardo Silva Almeida, Leonardo R Mendes

#### Descrição:
Participantes acessam formulários, preenchem questões e enviam avaliações. O sistema valida os campos obrigatórios, registra as respostas e atualiza o status da avaliação.

#### Funcionalidades implementadas:
- Exibição do formulário com questões ordenadas
- Renderização de campos de texto e múltipla escolha
- Validação de campos obrigatórios
- Registro das respostas associadas ao participante e à avaliação
- Atualização do status da avaliação para concluída após envio
- Exibição de mensagens de erro em caso de envio inválido

---

### 4. Importação de Dados por JSON

Responsável: Carlos Eduardo Silva Almeida

#### Descrição:
Permite importar dados estruturados do SIGAA via arquivo JSON, populando turmas, usuários e matrículas no sistema.

#### Funcionalidades implementadas:
- Upload de arquivo `.json` via formulário web
- Leitura e validação do conteúdo JSON
- Criação de turmas com base nos dados do arquivo
- Criação de usuários com perfil de participante
- Associação de usuários a turmas por meio de matrículas
- Geração de senha aleatória e envio de e-mail com link de configuração
- Evita duplicação de dados existentes
- Exibição de mensagem com contagem de registros criados ou erro de parsing

---

### 5. Exportação e Visualização de Resultados

Responsável: Carlos Eduardo Silva Almeida

#### Descrição:
Permite visualizar os resultados agregados de formulários respondidos e exportá-los para arquivos CSV.

#### Funcionalidades implementadas:
- Listagem de formulários com quantidade de respostas
- Visualização das respostas agregadas por questão
- Exibição de formulário sem respostas
- Geração de arquivo CSV com os resultados
- Mensagens de erro em caso de falha na exportação

---

### 6. Painel Administrativo

Responsável: Carlos Eduardo Silva Almeida

#### Descrição:
Tela inicial para administradores com acesso centralizado às funcionalidades do sistema.

#### Funcionalidades implementadas:
- Exibição de painel com seções para Templates, Formulários, Resultados e Importação
- Links diretos para criação e gerenciamento de cada funcionalidade
- Exibição de estatísticas de templates, formulários e usuários
- Diferenciação de interface para administrador e participante

---

### 7. Testes Automatizados

Responsável: Leonardo R Mendes

#### Descrição:
Testes automatizados foram incluídos para verificar o correto funcionamento de funcionalidades centrais do sistema.

#### Funcionalidades implementadas:
- Testes de integração com Capybara
- Testes unitários de lógica de negócio
- Validação de criação de formulários, templates e avaliação de usuários
