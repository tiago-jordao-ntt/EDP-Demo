# Plano de Implementação — US-001: Histórico de Alterações de Estado do Processo de Candidatura

---

## Contexto

A aplicação **Smart Interviews** não regista atualmente as alterações de estado de um processo de candidatura (`CandidateProcess`). Sempre que o estado é alterado, o valor anterior é sobrescrito e perde-se toda a rastreabilidade. Esta US implementa um mecanismo de histórico imutável que regista automaticamente cada mudança de estado, incluindo quem a realizou e quando, e apresenta essa informação de forma read-only no ecrã de detalhe do processo.

## Módulos Envolvidos

| Módulo | Papel |
|--------|-------|
| `SmartInterviews_CS` | Modelo de dados (nova entity) e lógica de negócio (nova SA e modificação de SAs existentes) |
| `SmartInterviews` | Interface (nova tab e aggregate de leitura no ecrã `CandidateProcessDetail`) |

---

## Dependências de Módulos (Manage Dependencies)

| Módulo Origem | Elemento | Tipo | Módulo Destino | Contexto |
|---------------|----------|------|----------------|----------|
| `SmartInterviews_CS` | `CandidateProcessStatusHistory` | Entity (Public) | `SmartInterviews` | Leitura no aggregate da screen |
| `Users` | `User` | Entity | `SmartInterviews` | Join para obter username (verificar se já existe) |

> **Nota:** Antes de adicionar a dependência do `User` entity, confirmar em `SmartInterviews` → Manage Dependencies se o `Users` module já está referenciado. Se sim, verificar se o entity `User` já está selecionado.

---

## Entidades e Ações Envolvidas

### Entities

#### Nova Entity: `CandidateProcessStatusHistory`

**Entity: `CandidateProcessStatusHistory`**
- Módulo: `SmartInterviews_CS`
- Public: `Yes`
- Description (EN): "Immutable audit log of status changes for a candidate process."

| Atributo | Tipo | Is Mandatory | Default Value | Descrição (EN) |
|----------|------|-------------|---------------|----------------|
| `Id` | CandidateProcessStatusHistory Identifier | Yes (auto) | — | "Primary key, auto-generated." |
| `CandidateProcessId` | CandidateProcess Identifier | Yes | — | "FK to the candidate process whose status changed." |
| `PreviousStatusId` | CandidateProcessStatus Identifier | No | NullIdentifier() | "Status before the change. Null when this is the initial creation entry." |
| `PreviousStatusName` | Text (100) | No | `""` | "Name of the previous status at time of change. Empty string on initial creation." |
| `NewStatusId` | CandidateProcessStatus Identifier | Yes | — | "Status assigned after the change." |
| `NewStatusName` | Text (100) | Yes | — | "Name of the new status at time of change." |
| `ChangedOn` | Date Time | Yes | CurrDateTime() | "Timestamp of the status change (server timezone)." |
| `ChangedBy` | User Identifier | Yes | GetUserId() | "Identifier of the user who performed the status change." |

> **Justificação de design:** Os campos `PreviousStatusName` e `NewStatusName` são armazenados como texto no momento do registo (desnormalização controlada). Isto garante que o histórico é fidedigno mesmo que os labels dos estados sejam alterados no futuro, e elimina a necessidade de joins duplos sobre a mesma entity no Aggregate da screen (padrão recomendado para logs de auditoria imutáveis em OutSystems).

> **Atributos de auditoria:** Para esta entity de histórico imutável, `ChangedOn` e `ChangedBy` substituem os atributos `CreatedOn`/`CreatedBy`. Não existem `UpdatedOn`/`UpdatedBy` (o registo nunca é editado) nem `IsActive` (o histórico nunca é desativado), tal como especificado na análise funcional.

#### Índice

| Índice | Atributo(s) | Unique | Justificação |
|--------|------------|--------|--------------|
| `Idx_CandidateProcessStatusHistory_ProcessId` | `CandidateProcessId` | No | "Otimizar filtros por processo — utilizado no Aggregate da screen para carregar o histórico de um processo específico." |

---

## Server Actions

### Nova Server Action: `CandidateProcessStatusHistoryCreate`

**Server Action: `CandidateProcessStatusHistoryCreate`**
- Módulo: `SmartInterviews_CS`
- Public: `No` — "Internal helper; only called by other Server Actions within the same module."
- Description (EN): "Creates an immutable history entry recording a status change for a candidate process."

**Parâmetros de Entrada (Inputs):**

| Input | Tipo | Mandatory | Description (EN) |
|-------|------|-----------|------------------|
| `CandidateProcessId` | CandidateProcess Identifier | Yes | "Identifier of the candidate process that changed status." |
| `PreviousStatusId` | CandidateProcessStatus Identifier | No | "Status before the change. Pass NullIdentifier() for initial creation." |
| `NewStatusId` | CandidateProcessStatus Identifier | Yes | "New status assigned to the process." |

**Parâmetros de Saída (Outputs):** *(nenhum — a action é fire-and-forget; erros técnicos propagam-se via exception)*

**Lógica (passo-a-passo):**

```
Passo 1 — Aggregate GetPreviousStatus
  Source: CandidateProcessStatus
  Filter: CandidateProcessStatus.Id = PreviousStatusId
  Max.Records: 1
  [Nota: Se PreviousStatusId = NullIdentifier(), o filtro não encontra nenhum registo
   e GetPreviousStatus.List.Current.CandidateProcessStatus.Name retorna "" (valor por defeito de Text)]

Passo 2 — Aggregate GetNewStatus
  Source: CandidateProcessStatus
  Filter: CandidateProcessStatus.Id = NewStatusId
  Max.Records: 1

Passo 3 — Assign (variável local HistoryRecord do tipo CandidateProcessStatusHistory)
  HistoryRecord.CandidateProcessId  = CandidateProcessId
  HistoryRecord.PreviousStatusId    = PreviousStatusId
  HistoryRecord.PreviousStatusName  = GetPreviousStatus.List.Current.CandidateProcessStatus.Name
  HistoryRecord.NewStatusId         = NewStatusId
  HistoryRecord.NewStatusName       = GetNewStatus.List.Current.CandidateProcessStatus.Name
  HistoryRecord.ChangedOn           = CurrDateTime()
  HistoryRecord.ChangedBy           = GetUserId()

Passo 4 — CreateEntity CandidateProcessStatusHistory
  Record: HistoryRecord

Passo 5 — End
```

> **Diagrama de lógica (PlantUML):** ver ficheiro `US-001-diagram-CandidateProcessStatusHistoryCreate.puml` (fluxo correspondente à action `CandidateProcessStatusHistoryCreate`).

---

### Server Action a Modificar: `CandidateProcessChangeStatus`

**Alteração:** Adicionar captura do estado anterior e chamada à `CandidateProcessStatusHistoryCreate` após a atualização bem-sucedida do estado.

**Modificação a aplicar ao fluxo existente:**

```
[INSERIR antes do nó que atualiza o CandidateProcess.CandidateProcessStatusId]

Passo NOVO A — Aggregate GetCurrentProcessStatus
  Source: CandidateProcess
  Filter: CandidateProcess.Id = CandidateProcessId   ← input parameter da action existente
  Max.Records: 1

Passo NOVO B — Assign (variável local OldStatusId do tipo CandidateProcessStatus Identifier)
  OldStatusId = GetCurrentProcessStatus.List.Current.CandidateProcess.CandidateProcessStatusId

[... nós existentes de atualização do status permanecem inalterados ...]

[INSERIR após o nó UpdateEntity CandidateProcess]

Passo NOVO C — Chamar Server Action CandidateProcessStatusHistoryCreate
  CandidateProcessId = CandidateProcessId   ← input parameter da action existente
  PreviousStatusId   = OldStatusId          ← variável local criada no passo B
  NewStatusId        = NewStatusId          ← input parameter da action existente (novo estado)
```

> **Diagrama de lógica (PlantUML):** ver ficheiro `US-001-diagram-CandidateProcessChangeStatus.puml` (fluxo completo após modificação).

---

### Server Action a Modificar: `CandidateProcessCreate`

**Alteração:** Após criar o `CandidateProcess` com o estado inicial, registar a entrada de histórico com estado anterior vazio.

**Modificação a aplicar ao fluxo existente:**

```
[INSERIR imediatamente após o nó CreateEntity CandidateProcess]

Passo NOVO A — Chamar Server Action CandidateProcessStatusHistoryCreate
  CandidateProcessId = CandidateProcess.Id    ← Id do registo acabado de criar (via CreateEntity output)
  PreviousStatusId   = NullIdentifier()       ← sem estado anterior (criação inicial)
  NewStatusId        = CandidateProcess.CandidateProcessStatusId
                        ← campo do registo criado com o estado inicial
```

> **Diagrama de lógica (PlantUML):** ver ficheiro `US-001-diagram-CandidateProcessCreate.puml` (fluxo após modificação).

---

## Aggregates

### Aggregate para a Screen `CandidateProcessDetail`

**Aggregate: `GetCandidateProcessStatusHistory`**
- Contexto: Preparation da screen `CandidateProcessDetail` (módulo `SmartInterviews`)
- Sources:
  - `CandidateProcessStatusHistory` (source principal)
  - Left Join `User` (do módulo `Users`) em `User.Id = CandidateProcessStatusHistory.ChangedBy`
- Filters: `CandidateProcessStatusHistory.CandidateProcessId = CandidateProcessId`
  - Onde `CandidateProcessId` é o input parameter da screen
- Max.Records: `100` — "Limite prático para o histórico de um processo; processos com mais de 100 alterações de estado são casos extraordinários."
- Sorting: `CandidateProcessStatusHistory.ChangedOn Descending` — "Mais recente primeiro."
- Calculated Attributes: *(nenhum necessário)*

---

## Screens

### Ecrã a Modificar: `CandidateProcessDetail`

**Screen: `CandidateProcessDetail`**
- Tipo: Detail
- Módulo: `SmartInterviews`
- Roles existentes: `Backoffice`, `Administrator`, `Backoffice_ReadOnly`, `Interviewer_Final` *(manter configuração existente — não alterar)*

**Alteração:** Adicionar uma nova tab **"Histórico de Estados"** ao grupo de tabs existente (ao lado de "Entrevistas", "Documentos", "Contratação").

#### Estrutura do conteúdo da nova tab

```
Tab "Histórico de Estados"
├── Container StatusHistory_Container
│   ├── [IF GetCandidateProcessStatusHistory.List.Empty = True]
│   │   └── Expression / Text: "Sem histórico de alterações de estado."
│   └── [IF GetCandidateProcessStatusHistory.List.Empty = False]
│       └── Table StatusHistory_Table
│           ├── Coluna "Data e Hora"
│           │   └── Expression: Format(GetCandidateProcessStatusHistory.List.Current
│           │                          .CandidateProcessStatusHistory.ChangedOn,
│           │                          "yyyy-MM-dd HH:mm:ss")
│           ├── Coluna "Utilizador"
│           │   └── Expression: GetCandidateProcessStatusHistory.List.Current.User.Username
│           ├── Coluna "Estado Anterior"
│           │   └── Expression:
│           │       If(GetCandidateProcessStatusHistory.List.Current
│           │           .CandidateProcessStatusHistory.PreviousStatusName = "",
│           │          "(criação)",
│           │          GetCandidateProcessStatusHistory.List.Current
│           │           .CandidateProcessStatusHistory.PreviousStatusName)
│           └── Coluna "Novo Estado"
│               └── Expression: GetCandidateProcessStatusHistory.List.Current
│                                .CandidateProcessStatusHistory.NewStatusName
```

> **CA-04 (Histórico apenas leitura):** A tabela deve ser renderizada sem botões de ação por linha, sem links de edição, e sem ações associadas às linhas. A tabela é puramente informativa.

---

## Segurança e Validações

| Aspeto | Detalhe |
|--------|---------|
| **Roles na nova tab** | A tab "Histórico de Estados" está dentro do ecrã `CandidateProcessDetail` que já tem Roles configuradas. Não é necessário restringir a tab individualmente — herda os Roles do ecrã. |
| **Imutabilidade do histórico** | A entity `CandidateProcessStatusHistory` é Public para leitura. Não existe nenhuma Server Action pública de Update/Delete sobre esta entity (RN-01, RN-02). |
| **Registo automático** | `CandidateProcessStatusHistoryCreate` é Private — não pode ser chamada diretamente da UI (RN-01). |
| **Utilizador registado** | `ChangedBy = GetUserId()` garante que é o utilizador autenticado na sessão ativa (RN-03). |
| **Data/hora do servidor** | `ChangedOn = CurrDateTime()` regista no fuso horário do servidor (RN-04). |

---

## Labels e Mensagens de UI

| Elemento | Texto (PT) | Widget / Contexto |
|----------|-----------|-------------------|
| Título da tab | `Histórico de Estados` | Tab no `CandidateProcessDetail` |
| Coluna 1 da tabela | `Data e Hora` | `StatusHistory_Table` — header |
| Coluna 2 da tabela | `Utilizador` | `StatusHistory_Table` — header |
| Coluna 3 da tabela | `Estado Anterior` | `StatusHistory_Table` — header |
| Coluna 4 da tabela | `Novo Estado` | `StatusHistory_Table` — header |
| Estado vazio | `Sem histórico de alterações de estado.` | `StatusHistory_Container` — mensagem CA-03 |
| Label criação inicial | `(criação)` | Expression na coluna "Estado Anterior" |

---

## Traduções

| Texto Original | es-ES | pt-PT | Contexto |
|----------------|-------|-------|----------|
| Histórico de Estados | Historial de Estados | Histórico de Estados | Título da tab em `CandidateProcessDetail` |
| Data e Hora | Fecha y Hora | Data e Hora | Header de coluna — `StatusHistory_Table` |
| Utilizador | Usuario | Utilizador | Header de coluna — `StatusHistory_Table` |
| Estado Anterior | Estado Anterior | Estado Anterior | Header de coluna — `StatusHistory_Table` |
| Novo Estado | Nuevo Estado | Novo Estado | Header de coluna — `StatusHistory_Table` |
| Sem histórico de alterações de estado. | Sin historial de cambios de estado. | Sem histórico de alterações de estado. | Mensagem de lista vazia — CA-03 |
| (criação) | (creación) | (criação) | Expression na coluna "Estado Anterior" para entrada inicial |

> **Processo:** Module → Export → Language Resources → traduzir colunas es-ES e pt-PT no Excel gerado → Module → Import → Language Resources → publicar → validar a aplicação em cada locale (es-ES e pt-PT).

---

## Diagramas PlantUML

| Ficheiro | Action |
|----------|--------|
| `US-001-diagram-CandidateProcessStatusHistoryCreate.puml` | `CandidateProcessStatusHistoryCreate` (nova SA) |
| `US-001-diagram-CandidateProcessChangeStatus.puml` | `CandidateProcessChangeStatus` (SA modificada) |
| `US-001-diagram-CandidateProcessCreate.puml` | `CandidateProcessCreate` (SA modificada) |

> Para gerar os diagramas, usar a skill **`plantuml-diagrams`** (`.claude/skills/plantuml-diagrams/SKILL.md`).

---

## Tabela de Tarefas de Implementação

| # | Tarefa | Tipo | Passos em Service Studio | Dependências | Complexidade |
|---|--------|------|--------------------------|--------------|--------------|
| **1** | Criar Entity `CandidateProcessStatusHistory` | Entity | 1. Abrir módulo `SmartInterviews_CS` no Service Studio 2. Aba **Data** → right-click em **Entities** → **Add Entity** → Nome: `CandidateProcessStatusHistory` 3. No painel Properties: definir **Public = Yes** e **Description**: `"Immutable audit log of status changes for a candidate process."` 4. Adicionar atributos (right-click na entity → **Add Entity Attribute**): — `CandidateProcessId` : CandidateProcess Identifier, Is Mandatory: Yes — `PreviousStatusId` : CandidateProcessStatus Identifier, Is Mandatory: No — `PreviousStatusName` : Text, Length: 100, Is Mandatory: No — `NewStatusId` : CandidateProcessStatus Identifier, Is Mandatory: Yes — `NewStatusName` : Text, Length: 100, Is Mandatory: Yes — `ChangedOn` : Date Time, Is Mandatory: Yes, Default Value: `CurrDateTime()` — `ChangedBy` : User Identifier, Is Mandatory: Yes 5. Para cada atributo, preencher a propriedade **Description** com o texto EN da tabela de atributos acima | — | Média |
| **2** | Criar Index em `CandidateProcessStatusHistory` | Index | 1. Na aba **Data** → expandir `CandidateProcessStatusHistory` → right-click em **Indexes** → **Add Index** 2. Nome: `Idx_CandidateProcessStatusHistory_ProcessId` 3. Arrastar o atributo `CandidateProcessId` para a coluna **Attributes** do index 4. **Unique**: No 5. Guardar (Ctrl+S) | 1 | Baixa |
| **3** | Criar Server Action `CandidateProcessStatusHistoryCreate` | Server Action | 1. Na aba **Logic** → expandir **Server Actions** → localizar a pasta do domínio "Candidate Process" (ou similar) → right-click → **Add Server Action** 2. Nome: `CandidateProcessStatusHistoryCreate`, **Public: No**, **Description**: `"Creates an immutable history entry recording a status change for a candidate process."` 3. Adicionar **Input Parameters** (painel direito → secção Input Parameters → right-click → Add Input Parameter): — `CandidateProcessId` : CandidateProcess Identifier, Is Mandatory: Yes — `PreviousStatusId` : CandidateProcessStatus Identifier, Is Mandatory: No — `NewStatusId` : CandidateProcessStatus Identifier, Is Mandatory: Yes 4. **Nenhum Output Parameter** 5. No fluxo da action (double-click para abrir o canvas): 5a. Arrastar **Aggregate** do toolbox para o fluxo → Nome: `GetPreviousStatus` → Sources: `CandidateProcessStatus` → Filters: `CandidateProcessStatus.Id = PreviousStatusId` → Max.Records: `1` 5b. Arrastar segundo **Aggregate** → Nome: `GetNewStatus` → Sources: `CandidateProcessStatus` → Filters: `CandidateProcessStatus.Id = NewStatusId` → Max.Records: `1` 5c. Criar **Local Variable** no painel direito: Nome `HistoryRecord`, Tipo: `CandidateProcessStatusHistory` 5d. Arrastar **Assign** → adicionar as seguintes atribuições: `HistoryRecord.CandidateProcessId = CandidateProcessId` / `HistoryRecord.PreviousStatusId = PreviousStatusId` / `HistoryRecord.PreviousStatusName = GetPreviousStatus.List.Current.CandidateProcessStatus.Name` / `HistoryRecord.NewStatusId = NewStatusId` / `HistoryRecord.NewStatusName = GetNewStatus.List.Current.CandidateProcessStatus.Name` / `HistoryRecord.ChangedOn = CurrDateTime()` / `HistoryRecord.ChangedBy = GetUserId()` 5e. Arrastar **Create Entity** → Entity: `CandidateProcessStatusHistory` → Source Record: `HistoryRecord` 5f. Ligar os nós em sequência: Start → GetPreviousStatus → GetNewStatus → Assign → CreateEntity → End | 1 | Média |
| **4** | Modificar `CandidateProcessChangeStatus` — capturar estado anterior | Server Action | 1. Na aba **Logic** → expandir Server Actions → abrir `CandidateProcessChangeStatus` 2. Identificar o input parameter que representa o Id do processo (ex.: `CandidateProcessId`) e o que representa o novo estado (ex.: `NewStatusId`) 3. Criar **Local Variable** no painel direito: Nome `OldStatusId`, Tipo: `CandidateProcessStatus Identifier` 4. Antes do nó que atualiza o estado do `CandidateProcess`, inserir **Aggregate** → Nome: `GetCurrentProcessStatus` → Sources: `CandidateProcess` → Filters: `CandidateProcess.Id = CandidateProcessId` → Max.Records: `1` 5. Inserir **Assign** após `GetCurrentProcessStatus`: `OldStatusId = GetCurrentProcessStatus.List.Current.CandidateProcess.CandidateProcessStatusId` 6. Após o nó **UpdateEntity CandidateProcess** existente (após o update do estado), inserir chamada à action **CandidateProcessStatusHistoryCreate**: — CandidateProcessId = *input param do processo* — PreviousStatusId = OldStatusId — NewStatusId = *input param do novo estado* 7. Confirmar que a ligação dos nós no fluxo está correcta: ...(nós existentes)... → GetCurrentProcessStatus → Assign OldStatusId → ...(nós existentes de update)... → CandidateProcessStatusHistoryCreate → ...(fim existente) | 3 | Média |
| **5** | Modificar `CandidateProcessCreate` — registar estado inicial | Server Action | 1. Na aba **Logic** → expandir Server Actions → abrir `CandidateProcessCreate` 2. Localizar o nó **CreateEntity CandidateProcess** no fluxo 3. Imediatamente após esse nó, inserir chamada à action **CandidateProcessStatusHistoryCreate**: — CandidateProcessId = `CreateCandidateProcess.Id` *(output do nó CreateEntity)* — PreviousStatusId = `NullIdentifier()` — NewStatusId = `CandidateProcess.CandidateProcessStatusId` *(campo do record de input que contém o estado inicial)* 4. Confirmar que a ligação dos nós no fluxo está correcta: CreateEntity → CandidateProcessStatusHistoryCreate → ...(nós seguintes existentes) | 3 | Média |
| **6** | Publicar `SmartInterviews_CS` | Deploy | 1. Confirmar que não existem erros (painel Errors/Warnings) 2. **1-Click Publish** (F5 ou botão Publish) 3. Aguardar conclusão sem erros | 1, 2, 3, 4, 5 | Baixa |
| **7** | Adicionar dependência de `CandidateProcessStatusHistory` no módulo UI | Dependência | 1. Abrir módulo `SmartInterviews` no Service Studio 2. Menu **Module** → **Manage Dependencies** (Ctrl+Q) 3. Na coluna esquerda, procurar `SmartInterviews_CS` 4. Expandir `SmartInterviews_CS` → expandir **Entities** → selecionar `CandidateProcessStatusHistory` (checkbox) 5. Verificar se o entity `User` (do módulo `Users`) já está selecionado em **Users** → **Entities**; se não estiver, selecioná-lo também 6. Clicar **Apply** → **OK** | 6 | Baixa |
| **8** | Adicionar Aggregate `GetCandidateProcessStatusHistory` na Preparation de `CandidateProcessDetail` | Aggregate | 1. Na aba **Interface** → expandir **UI Flows** → **Backoffice** → abrir o ecrã `CandidateProcessDetail` 2. No painel direito (ou double-click na Preparation), abrir a **Preparation** action 3. Arrastar **Aggregate** do toolbox para o final do fluxo da Preparation → Nome: `GetCandidateProcessStatusHistory` 4. Configurar o Aggregate: — Sources: arrastar `CandidateProcessStatusHistory` → depois arrastar `User` → selecionar **Left Join** → Join condition: `User.Id = CandidateProcessStatusHistory.ChangedBy` — Filters: `CandidateProcessStatusHistory.CandidateProcessId = CandidateProcessId` *(onde `CandidateProcessId` é o input parameter da screen; ajustar nome conforme o parameter real existente)* — Max.Records: `100` — Sorting: `CandidateProcessStatusHistory.ChangedOn Descending` 5. Guardar (Ctrl+S) | 7 | Média |
| **9** | Adicionar tab "Histórico de Estados" e tabela no ecrã `CandidateProcessDetail` | Screen | 1. Com `CandidateProcessDetail` aberto, localizar na **widget tree** o container ou componente de tabs existente (com as tabs "Entrevistas", "Documentos", "Contratação") 2. Adicionar uma nova **Tab** (right-click no componente de tabs → Add Tab ou arrastar Tab item do Toolbox) → Label: `Histórico de Estados` 3. No conteúdo da nova tab, adicionar um **Container** → Nome: `StatusHistory_Container` 4. Dentro do `StatusHistory_Container`, adicionar um widget **If** (ou usar Container com visibilidade condicional): — Condição: `GetCandidateProcessStatusHistory.List.Empty` — **Ramo True (lista vazia):** adicionar um widget **Text** ou **Expression** com o valor: `"Sem histórico de alterações de estado."` — **Ramo False (tem registos):** adicionar **Table** → Nome: `StatusHistory_Table` 5. Configurar as colunas da `StatusHistory_Table` (right-click na tabela → Add Column para cada uma): — Coluna **"Data e Hora"**: Expression = `Format(GetCandidateProcessStatusHistory.List.Current.CandidateProcessStatusHistory.ChangedOn, "yyyy-MM-dd HH:mm:ss")` — Coluna **"Utilizador"**: Expression = `GetCandidateProcessStatusHistory.List.Current.User.Username` — Coluna **"Estado Anterior"**: Expression = `If(GetCandidateProcessStatusHistory.List.Current.CandidateProcessStatusHistory.PreviousStatusName = "", "(criação)", GetCandidateProcessStatusHistory.List.Current.CandidateProcessStatusHistory.PreviousStatusName)` — Coluna **"Novo Estado"**: Expression = `GetCandidateProcessStatusHistory.List.Current.CandidateProcessStatusHistory.NewStatusName` 6. Confirmar que a tabela **não tem** botões de ação, edit links, nem actions nas linhas (CA-04 — read-only) 7. Guardar (Ctrl+S) | 8 | Alta |
| **10** | Traduzir novos textos (es-ES e pt-PT) | Tradução | 1. Com `SmartInterviews` aberto → menu **Module** → **Export** → **Language Resources** 2. Guardar o ficheiro Excel gerado 3. Abrir o Excel → localizar as seguintes strings pela coluna "Original": "Histórico de Estados", "Data e Hora", "Utilizador", "Estado Anterior", "Novo Estado", "Sem histórico de alterações de estado.", "(criação)" 4. Preencher a coluna **es-ES** e a coluna **pt-PT** com os valores da tabela de traduções acima 5. Guardar o Excel 6. Service Studio → menu **Module** → **Import** → **Language Resources** → selecionar o ficheiro Excel atualizado 7. Guardar (Ctrl+S) | 9 | Baixa |
| **11** | Publicar `SmartInterviews` e testar | Deploy | 1. Confirmar ausência de erros no painel Errors/Warnings 2. **1-Click Publish** (F5) 3. Aguardar conclusão 4. **Testes funcionais:** — Criar um novo processo de candidatura → verificar que é criada uma entrada de histórico com PreviousStatusName vazio e NewStatusName = estado inicial (CA-05) — Alterar o estado de um processo existente → verificar que é criada uma nova entrada de histórico com PreviousStatusName = estado anterior e NewStatusName = novo estado (CA-01) — Aceder ao `CandidateProcessDetail` → verificar que a tab "Histórico de Estados" existe e lista as entradas por ordem decrescente de data (CA-02) — Aceder a um processo sem alterações de estado → verificar a mensagem "Sem histórico de alterações de estado." (CA-03) — Confirmar que não existem opções de edição/eliminação na tabela (CA-04) 5. Testar a aplicação com locale **es-ES**: confirmar que os textos aparecem em espanhol 6. Testar com locale **pt-PT**: confirmar textos em português | 10 | Baixa |

---

## Checklist Final

- [x] Entities e actions seguem naming conventions do projeto (`Entity + Action`, PascalCase inglês)
- [x] Condições de filtro nos Aggregates usam expressões exactas com tipos correctos (`NullIdentifier()` para Identifiers)
- [x] Contrato completo de `CandidateProcessStatusHistoryCreate` documentado (inputs, tipos, descrições, lógica passo-a-passo)
- [x] Para cada Aggregate: Sources, Filters, Max.Records e Sorting documentados
- [x] Screen `CandidateProcessDetail`: aggregate, widgets e expressões documentados
- [x] Nomes de widgets são descritivos (`StatusHistory_Container`, `StatusHistory_Table`)
- [x] Referências a diagramas PlantUML incluídas para as 3 actions relevantes
- [x] `ErrorMessage` não aplicável (action privada sem outputs; erros técnicos propagados via exception)
- [x] Roles não alteradas na screen (herda configuração existente)
- [x] Dependências de módulos documentadas (Manage Dependencies)
- [x] Tabela de traduções completa com textos finais em es-ES e pt-PT
- [x] Tabela de labels e mensagens de UI incluída
- [x] Atributos de auditoria presentes: `ChangedOn` (≡ CreatedOn) e `ChangedBy` (≡ CreatedBy); sem UpdatedOn/UpdatedBy/IsActive por ser registo imutável (justificado na análise funcional)
- [x] Nível de detalhe ultra-completo: passos com navegação real em Service Studio, valores exactos, expressões completas
