# Análise de Qualidade - TaskWave

## Riscos de Qualidade

1. Risco de sobrecarga do sistema com muitos usuários (performance).
2. Risco de duplicação de tarefas.
3. Risco de duplicidade de usuários cadastrados.
4. Risco de registro incorreto de datas.
5. Erro na exclusão de tarefas.
6. Falhas de segurança.
7. Prioridade incorreta das tarefas.
8. Problemas de autenticação.
9. Lembretes de tarefas vencidas não enviados.
10. Perda de dados ao criar ou editar tarefas.

---

## Perguntas para o Time de Produto

1. O cadastro exige confirmação por e-mail?
2. Quais são os campos obrigatórios?
3. A prioridade da tarefa pode ser alterada após sua criação?
4. Como será realizado o envio dos lembretes de tarefas vencidas?
5. Os lembretes devem ser enviados apenas uma vez ou em intervalos definidos?
6. Os usuários podem visualizar tarefas criadas por outros usuários?
7. Quando uma tarefa é marcada como concluída, ela continua visível?
8. A data de vencimento é obrigatória?

---

## Checklist Inicial de Qualidade

### 1. Requisitos

* Os requisitos estão documentados?
* Quais são os critérios de aceitação para cada funcionalidade?
* As regras de negócio estão claras?
* Existem fluxos definidos para erros e exceções?

### 2. Cadastro de Usuários

* Quais campos são obrigatórios?
* Existe validação por e-mail e senha?
* Existem regras para evitar cadastros duplicados?

### 3. Gestão de Tarefas

* Está claro como criar uma tarefa?
* Está claro como editar uma tarefa?
* Está claro como concluir uma tarefa?
* Está claro como excluir uma tarefa?

### 4. Prioridades

* As prioridades Baixa, Média e Alta estão definidas?
* Existe uma prioridade padrão ao criar uma tarefa?

### 5. Lembretes

* Está definido quando uma tarefa é considerada vencida?
* Está definido como o lembrete será enviado?
* Está definido se haverá um ou mais lembretes?

### 6. Segurança

* Os usuários só podem acessar suas próprias informações?
* Existem regras de autenticação e autorização?

### 7. Testabilidade

* Todos os requisitos podem ser testados?
* Existem cenários positivos e negativos identificados?
* Os critérios de sucesso estão claros?

---

## Cenários Críticos para Teste

### 1. Cadastro de Novo Usuário

**Objetivo:** Garantir que os usuários consigam criar uma conta corretamente.

**Teste:**

* Preencher todos os campos com dados válidos.
* Confirmar o cadastro.
* Verificar se a conta foi criada com sucesso.

**Risco:** Usuários não conseguirem acessar o sistema.

---

### 2. Criação de Tarefa com Prioridade

**Objetivo:** Verificar se uma tarefa pode ser criada e receber a prioridade correta.

**Teste:**

* Criar tarefas com prioridade Baixa, Média e Alta.
* Salvar a tarefa.
* Confirmar se a prioridade exibida é a mesma selecionada.

**Risco:** Organização incorreta das tarefas.

---

### 3. Edição de Tarefa Existente

**Objetivo:** Garantir que o usuário consiga alterar e salvar suas tarefas com sucesso.

**Teste:**

* Editar título, prioridade, descrição e data de vencimento.
* Salvar as alterações.
* Reabrir a tarefa e validar os dados.

**Risco:** Perda de informações importantes.

---

### 4. Conclusão de Tarefa Vencida

**Objetivo:** Verificar o comportamento ao concluir uma tarefa já vencida.

**Teste:**

* Criar uma tarefa com data de vencimento passada.
* Marcar a tarefa como concluída.
* Confirmar se o status muda corretamente e se os lembretes são interrompidos.

**Risco:** Status inconsistente ou envio indevido de notificações.

---

### 5. Envio de Lembrete para Tarefa Vencida

**Objetivo:** Garantir que o sistema notifique o usuário quando a tarefa estiver vencida.

**Teste:**

* Criar uma tarefa com data de vencimento próxima.
* Aguardar o vencimento.
* Verificar se o lembrete foi enviado no momento correto.

**Risco:** Usuários perderem prazos importantes devido a falhas nas notificações.
