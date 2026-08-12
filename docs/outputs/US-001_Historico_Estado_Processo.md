# US-001 — Histórico de Alterações de Estado do Processo de Candidatura

---

## Identificação

| Campo              | Valor                                      |
|--------------------|--------------------------------------------|
| **ID**             | US-001                                     |
| **Título**         | Histórico de Alterações de Estado do Processo de Candidatura |
| **Módulo**         | SmartInterviews / SmartInterviews_CS       |
| **Prioridade**     | Alta                                       |
| **Story Points**   | 5                                          |
| **Sprint**         | A definir                                  |

---

## Descrição

**Como** utilizador de Backoffice,  
**Quero** visualizar o histórico completo de alterações de estado de um processo de candidatura,  
**Para que** possa rastrear a evolução do processo, identificar quando e por quem foram efetuadas alterações, e garantir rastreabilidade auditável de todo o ciclo de vida da candidatura.

---

## Contexto e Problema

Atualmente, quando o estado de um processo de candidatura é alterado (por exemplo, de *Em Curso* para *Aprovado*, ou de *Em Curso* para *Rejeitado*), essa informação é simplesmente sobrescrita no registo de `CandidateProcess`. Não existe qualquer mecanismo que preserve o estado anterior, a data/hora da alteração, nem o utilizador responsável pela mesma.

Esta lacuna impede que a equipa de Backoffice:
- Audite o histórico de decisões tomadas sobre um candidato;
- Identifique rapidamente em que fase o processo se encontrou em cada momento;
- Justifique perante gestores ou candidatos a cronologia das alterações.

---

## Critérios de Aceitação

### CA-01 — Registo automático de alterações de estado
**Dado que** existe um processo de candidatura com um estado atribuído,  
**Quando** o utilizador altera o estado do processo (via ecrã `CandidateProcessDetail`),  
**Então** o sistema deve registar automaticamente uma entrada de histórico com:
- Data e hora da alteração (timestamp do momento exato);
- Utilizador que realizou a alteração (nome de utilizador do sistema);
- Estado anterior ao momento da alteração;
- Novo estado atribuído.

### CA-02 — Visualização do histórico no detalhe do processo
**Dado que** existe pelo menos uma entrada no histórico de estados de um processo,  
**Quando** o utilizador de Backoffice acede ao ecrã `CandidateProcessDetail`,  
**Então** deve visualizar uma secção "Histórico de Estados" com a lista de alterações ordenadas da mais recente para a mais antiga, apresentando para cada registo:
- Data e hora;
- Utilizador responsável pela alteração;
- Estado anterior;
- Novo estado.

### CA-03 — Histórico sem registos
**Dado que** um processo de candidatura nunca sofreu alterações de estado desde a sua criação,  
**Quando** o utilizador acede à secção "Histórico de Estados",  
**Então** o sistema apresenta a mensagem: *"Sem histórico de alterações de estado."*

### CA-04 — Histórico é apenas de leitura
**Dado que** o utilizador visualiza a secção "Histórico de Estados",  
**Quando** tenta interagir com os registos do histórico,  
**Então** não deve existir qualquer opção de edição, eliminação ou criação manual de registos de histórico — a secção é estritamente informativa.

### CA-05 — Registo na criação do processo
**Dado que** um novo processo de candidatura é criado com um estado inicial,  
**Quando** o processo é guardado pela primeira vez,  
**Então** o sistema deve registar a entrada inicial no histórico com estado anterior vazio e novo estado igual ao estado inicial atribuído.

---

## Regras de Negócio

| ID    | Regra |
|-------|-------|
| RN-01 | O registo no histórico é sempre automático — nunca pode ser criado ou modificado manualmente pelo utilizador. |
| RN-02 | O histórico é imutável: uma vez criado, um registo não pode ser editado nem eliminado, mesmo por administradores. |
| RN-03 | O campo "Utilizador" no histórico deve corresponder ao `Username` da sessão ativa no momento da alteração. |
| RN-04 | A data/hora é registada no fuso horário do servidor. |
| RN-05 | Todos os estados (anterior e novo) são referenciados pela entidade `CandidateProcessStatus`. |

---

## Âmbito — O que está INCLUÍDO

- Nova entidade de histórico no módulo `SmartInterviews_CS`.
- Lógica de registo automático integrada na Server Action `CandidateProcessChangeStatus`.
- Lógica de registo do estado inicial integrada na Server Action `CandidateProcessCreate`.
- Novo Aggregate para leitura do histórico, exposto pelo módulo CS.
- Secção de histórico (Web Block ou Table) no ecrã `CandidateProcessDetail` do módulo `SmartInterviews`.

## Âmbito — O que está EXCLUÍDO

- Notificações por email ou alertas ao alterar o estado (fora do âmbito desta US).
- Exportação do histórico para ficheiro (fora do âmbito desta US).
- Histórico de alterações de outros campos para além do estado (fora do âmbito desta US).
- Alteração do comportamento das ações de fecho administrativo (`CandidateProcessAdministrativeClosing`) — será analisado em US futura.

---

## Mockup / Descrição Visual

Na página `CandidateProcessDetail`, adicionar uma nova **tab** com o título **"Histórico de Estados"** junto às tabs existentes ("Entrevistas", "Documentos", "Contratação"), apresentando uma tabela com as colunas:

| Data e Hora          | Utilizador        | Estado Anterior   | Novo Estado   |
|----------------------|-------------------|-------------------|---------------|
| 2024-03-15 10:32:00  | joao.silva        | Em Curso          | Aprovado      |
| 2024-03-10 09:15:00  | ana.costa         | Pré-Qualificação  | Em Curso      |
| 2024-03-08 14:00:00  | joao.silva        | *(criação)*       | Pré-Qualificação |

> Nota: a linha de criação pode apresentar o estado anterior como vazio ou com o label "*(criação)*".

---

## Dependências

| Tipo         | Descrição |
|--------------|-----------|
| **Entidade** | `CandidateProcess` — entidade principal cujo campo `CandidateProcessStatusId` é rastreado. |
| **Entidade** | `CandidateProcessStatus` — tabela de lookup dos estados possíveis. |
| **Action**   | `CandidateProcessChangeStatus` — deve ser alterada para registar o histórico. |
| **Action**   | `CandidateProcessCreate` — deve ser alterada para registar o estado inicial. |
| **Ecrã**     | `CandidateProcessDetail` — ecrã onde o histórico será apresentado. |

---

## Notas Adicionais

- A nova entidade de histórico deve respeitar as convenções do projeto: incluir os atributos de auditoria `CreatedOn` e `CreatedBy` (não são necessários `UpdatedOn`/`UpdatedBy` dado que o registo é imutável).
- O atributo `IsActive` não é aplicável nesta entidade, dado que o histórico nunca deve ser desativado.
- Labels e mensagens ao utilizador devem ser em **Português**.
- Nomes técnicos (entidade, atributos, actions) devem ser em **Inglês**, seguindo a convenção `Entity + Action` do projeto.
