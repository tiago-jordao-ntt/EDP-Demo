---
description: "Guia para planos de implementação OutSystems em Service Studio. Usar quando: criar plano de implementação, plano de correção, tarefas de desenvolvimento, traduções, operações em Service Studio."
applyTo: ".github/agents/**"
---

# Guia de Planos de Implementação — Service Studio

Este guia centraliza as regras, a terminologia e o formato de output para planos de implementação OutSystems no Service Studio. Deve ser consultado por qualquer agente que produza tarefas de implementação ou correção.

**Norma de detalhe:** todos os planos de implementação devem ser **ultra detalhados**, ao nível de um "how-to" para developer júnior que não conheça OutSystems — isto inclui descrever contratos completos de actions (inputs, outputs, tipos, descrições), lógica passo-a-passo dentro de cada action, configuração detalhada de Aggregates (filtros exactos, Max.Records, ordenação), estruturas de variáveis de ecrã, nomes recomendados de widgets e ações de ecrã, e expressões exactas a usar em condições e assigns.

---

## 1. Princípios Gerais

- Cada tarefa deve ser descrita como **passos concretos que o developer executa no Service Studio**
- Usar a **terminologia e navegação real** da ferramenta (abas, menus, right-clicks)
- Cada tarefa deve ser **atómica** e **executável de forma independente**
- Definir **dependências** explícitas entre tarefas
- Estimar **complexidade relativa** (Baixa / Média / Alta)
- **Código / nomes técnicos**: sempre em Inglês
- **Labels, mensagens ao utilizador, ErrorMessage**: sempre em Português
- Cada plano deve começar com um breve **Contexto** (2–3 frases sobre o objetivo de negócio) e listar os **Módulos envolvidos**

---

## 2. Operações Comuns — Como Descrever

| Operação | Passos em Service Studio |
|----------|--------------------------|
| Criar Entity | Aba Data → right-click em Entities → Add Entity → definir nome e atributos |
| Adicionar Atributo a Entity | Aba Data → expandir Entity → right-click → Add Entity Attribute → definir nome, tipo, Is Mandatory, Default Value |
| Criar Static Entity | Aba Data → right-click em Entities → Add Static Entity → adicionar Records com valores |
| Criar Server Action | Aba Logic → right-click em Server Actions → Add Server Action → definir nome, Input/Output Parameters → construir fluxo |
| Modificar Server Action | Aba Logic → expandir Server Actions → abrir a action → navegar ao nó específico do fluxo → editar |
| Criar Client Action | Abrir o Screen em questão → secção Client Actions → right-click → Add Client Action |
| Criar Screen Action | Abrir o Screen → widget tree → selecionar widget → painel Properties → associar ou criar novo Handler |
| Criar Aggregate | Dentro de uma Action ou Data Action → arrastar Aggregate do toolbox → aba Sources → adicionar Entity → aba Filters → adicionar condições → aba Sorting se necessário |
| Criar Data Action | Abrir o Screen → secção Data → right-click → Add Data Action → adicionar lógica (Aggregates, Assigns, etc.) |
| Alterar ecrã (widget tree) | Aba Interface → expandir Screens → abrir o ecrã → localizar posição na widget tree → arrastar/editar widgets |
| Adicionar widget | No editor visual do ecrã → arrastar widget do Toolbox → configurar propriedades no painel Properties à direita |
| Adicionar validação | No fluxo da Action → arrastar nó If → definir condição → no ramo True/False conforme lógica → arrastar Assign com ErrorMessage e terminar |
| Modificar Aggregate existente | Abrir a Action que contém o Aggregate → double-click no Aggregate → ajustar Sources / Filters / Sorting / Calculated Attributes |
| Criar Index | Aba Data → expandir Entity → right-click em Indexes → Add Index → selecionar atributos → definir Unique se aplicável |
| Criar Role | Aba Logic → expandir Roles → right-click → Add Role → definir nome |
| Associar Role a Screen | Selecionar Screen → painel Properties → secção Roles → ativar os Roles permitidos |
| Criar Exception | Aba Logic → right-click em Exceptions → Add User Exception → definir nome |
| Criar Structure | Aba Data → right-click em Structures → Add Structure → adicionar Attributes |
| Adicionar Dependência | Menu Manage Dependencies (Ctrl+Q) → procurar módulo → selecionar Entity/Action/Structure → OK |
| Criar Local Variable | Abrir Screen/Action → painel direito → secção Local Variables → right-click → Add Local Variable → definir nome e tipo |

---

## 3. Naming Conventions

### 3.1. Entidades e Atributos

| Elemento | Convenção | Exemplo |
|----------|-----------|---------|
| Entity | PascalCase, singular, em inglês | `Candidate`, `Interview` |
| Entity Attribute | PascalCase | `FirstName`, `CreatedOn` |
| Foreign Key | `<EntityName>Id` | `CandidateId`, `InterviewId` |
| Static Entity | PascalCase, singular | `InterviewStatus`, `ProcessType` |
| Index | `Idx_<Entity>_<Atributo(s)>` | `Idx_Candidate_Email` |

### 3.2. Ações (Server / Client / Screen)

| Tipo de Action | Convenção | Exemplos |
|----------------|-----------|----------|
| CRUD principal | `<Entity>_CreateOrUpdate` | `QcStore_CreateOrUpdate` |
| Validação | `Validate<Entity><Rule>` | `ValidateStoreCodeUnique` |
| Mudança de estado | `Change<Entity>Status` | `ChangeStoreStatus` |
| Obter por Id | `<Entity>GetById` | `CandidateGetById` |
| Screen Action (save) | `Save<Entity>_Action` | `SaveStore_Action` |
| Screen Action (filtro) | `Filter<Entity>_Action` | `FilterCandidates_Action` |
| Screen Action (status) | `Change<Entity>Status_Action` | `ChangeStoreStatus_Action` |
| Client Action (evento) | `On<Evento>` | `OnSaveClick`, `OnFilterChange` |

### 3.3. Screens e Widgets

| Elemento | Convenção | Exemplos |
|----------|-----------|----------|
| Screen (lista) | `<Entity>List` | `CandidateList`, `StoreList` |
| Screen (detalhe) | `<Entity>Detail` | `CandidateDetail`, `StoreDetail` |
| Widget (input) | `<Campo>_Input` | `StoreName_Input`, `Email_Input` |
| Widget (dropdown) | `<Campo>_Dropdown` | `StatusFilter_Dropdown` |
| Widget (botão) | `<Ação>_Button` | `Save_Button`, `NewStore_Button` |
| Widget (container) | `<Propósito>_Container` | `ErrorMessage_Container`, `Filters_Container` |
| Widget (tabela) | `<Entity>_Table` | `Candidates_Table` |

> **Regra**: Evitar nomes genéricos como `Button1`, `Container3`, `Input2`. O nome deve sempre reflectir o propósito.

### 3.4. Structures e Variáveis

| Elemento | Convenção | Exemplos |
|----------|-----------|----------|
| Structure | PascalCase descritivo | `CandidateStructureToExcel`, `Stores_List_Vars` |
| Structure para filtros de lista | `<Entity>_List_Vars` | `Stores_List_Vars`, `Interviews_List_Vars` |
| Local Variable | PascalCase descritivo | `IsEditing`, `SelectedCandidateId` |
| Local Variable (record) | `<Entity>Record` | `StoreRecord`, `CandidateRecord` |
| Local Variable (título dinâmico) | `<Entity>DetailTitle` | `StoreDetailTitle` |

---

## 4. Documentação de Entidades no Plano

Para cada entidade nova ou alterada, o plano deve incluir:

### 4.1. Tabela de definição da Entity

```markdown
**Entity: `<NomeDaEntity>`**
- Módulo: `<módulo>`
- Descrição (EN): "<descrição curta do propósito>"

| Atributo | Tipo | Is Mandatory | Default Value | Descrição (EN) |
|----------|------|-------------|---------------|----------------|
| Name     | Text (100) | Yes | — | "Display name of the entity" |
| Code     | Text (20) | Yes | — | "Unique business code" |
| IsActive | Boolean | Yes | True | "Soft-delete flag" |
| CreatedOn | Date Time | No | CurrDateTime() | "Record creation timestamp" |
| CreatedBy | User Identifier | No | GetUserId() | "User who created the record" |
| UpdatedOn | Date Time | No | — | "Last update timestamp" |
| UpdatedBy | User Identifier | No | — | "User who last updated" |
```

### 4.2. Atributos de auditoria obrigatórios

Todas as entidades de negócio devem incluir os atributos de auditoria:

| Atributo | Tipo | Preenchido em | Expressão |
|----------|------|---------------|-----------|
| `CreatedOn` | Date Time | Criação | `CurrDateTime()` |
| `CreatedBy` | User Identifier | Criação | `GetUserId()` |
| `UpdatedOn` | Date Time | Edição | `CurrDateTime()` |
| `UpdatedBy` | User Identifier | Edição | `GetUserId()` |
| `IsActive` | Boolean | Criação (default True) | Alterado via `Change<Entity>Status` |

### 4.3. Índices

Sempre que houver validações de unicidade ou filtros frequentes, documentar:

```markdown
| Índice | Atributo(s) | Unique | Justificação |
|--------|------------|--------|--------------|
| Idx_Store_Code | Code | Yes | "Garantir unicidade do código da loja" |
| Idx_Store_IsActive | IsActive | No | "Otimizar filtros por estado ativo" |
```

### 4.4. Identificadores seguros (GUID) — Quando Aplicável

Para entidades expostas em URLs ou integrações:
- Atributo `Guid : Text (36)` na entidade
- Índice único `Idx_<Entity>_Guid` (`Unique = Yes`)
- Na action `<Entity>_CreateOrUpdate`: se `Entity.Guid = ""` → `Entity.Guid = GenerateGuid()` antes do Create
- `GenerateGuid()` vem do módulo **System** (verificar dependências com Ctrl+Q)

---

## 5. Contrato de Server Actions — Documentação Obrigatória

Para cada Server Action relevante, o plano deve documentar o **contrato completo**:

### 5.1. Cabeçalho da Action

```markdown
**Server Action: `<NomeDaAction>`**
- Módulo: `<módulo>`
- Public: Yes / No — "<justificação>"
- Description (EN): "<descrição de 1 frase do propósito>"
```

### 5.2. Parâmetros de Entrada (Inputs)

Para cada input, documentar:

```markdown
| Input | Tipo | Mandatory | Description (EN) |
|-------|------|-----------|------------------|
| Store | QcStore Record | Yes | "Store data to be created or updated, coming from the UI form." |
| UserId | User Identifier | Yes | "Identifier of the user performing the operation." |
```

### 5.3. Parâmetros de Saída (Outputs)

```markdown
| Output | Tipo | Description (EN) |
|--------|------|------------------|
| SavedStoreId | QcStore Identifier | "Identifier of the store that was created or updated." |
| ErrorMessage | Text | "Error message to return to the UI. Empty string on success." |
```

### 5.4. Padrão de outputs recomendado

- `Saved<Entity>Id : <Entity> Identifier` — Id do registo criado/atualizado
- `ErrorMessage : Text` — mensagem de erro para a UI; vazio em caso de sucesso

---

## 6. Lógica de Server Actions — Padrões Obrigatórios

Ao documentar a lógica de uma action, descrever como **passos numerados** com as expressões exactas que o developer deve usar.

### 6.1. Deteção de Novo vs Edição

**Nunca** usar variável local `IsNew`. Usar diretamente:
- **Novo**: `Entity.Id = NullIdentifier()`
- **Edição**: `Entity.Id <> NullIdentifier()`

### 6.2. Validação de campos obrigatórios

**Para Text**: usar sempre `Trim()`:
```
Trim(Store.StoreName) = ""
Trim(Store.StoreCode) = ""
```

Combinações com `OR`:
```
Trim(Company.CompanyName) = "" OR Trim(Company.CompanyCode) = ""
```

**Para Identifier**: usar `NullIdentifier()`:
```
UserId = NullIdentifier()
StoreId = NullIdentifier() AND SecurityCompanyId = NullIdentifier()
```

### 6.3. Padrão de erro

Em qualquer erro de validação ou regra de negócio:
1. `Assign` → `ErrorMessage = "<mensagem em PT clara>"`
2. `Assign` → `Saved<Entity>Id = NullIdentifier()`
3. **End** (terminar a action imediatamente — não continuar o fluxo)

### 6.4. Validações de unicidade / regras complexas

- Chamar uma action `Validate<Rule>` dedicada (ex.: `ValidateStoreCodeUnique`)
- Se `IsValid = False` → copiar `ErrorMessage` retornada → `Saved<Entity>Id = NullIdentifier()` → End

### 6.5. Padrão Create vs Update com auditoria

**Se `Entity.Id = NullIdentifier()` (novo):**
1. Assign campos de auditoria:
   - `Entity.CreatedOn = CurrDateTime()`
   - `Entity.CreatedBy = GetUserId()`
   - `Entity.IsActive = True` (se aplicável)
   - `Entity.Guid = GenerateGuid()` (se a entity tiver Guid e `Entity.Guid = ""`)
2. `CreateEntity <Entity>` (arrastar da toolbox o nó Create com a entity correspondente)

**Se `Entity.Id <> NullIdentifier()` (edição):**
1. `Get<Entity>ById` — obter o registo atual (Aggregate com `Max.Records = 1`, filtro `<Entity>.Id = InputEntity.Id`)
2. Assign apenas dos campos editáveis (nunca sobrescrever `CreatedOn`, `CreatedBy`)
3. Assign campos de auditoria de update:
   - `Entity.UpdatedOn = CurrDateTime()`
   - `Entity.UpdatedBy = GetUserId()`
4. `UpdateEntity <Entity>`

### 6.6. Finalização (sucesso)

1. `Assign` → `Saved<Entity>Id = <Entity>.Id`
2. `Assign` → `ErrorMessage = ""`
3. End

### 6.7. Exemplo completo de lógica — `<Entity>_CreateOrUpdate`

```
Passo 1 — If: Trim(Entity.Name) = "" OR Trim(Entity.Code) = ""
  → True: Assign ErrorMessage = "Por favor, preencha todos os campos obrigatórios."
         Assign SavedEntityId = NullIdentifier()
         End
  → False: continuar

Passo 2 — Chamar ValidateEntityCodeUnique(Entity.Code, Entity.Id)
  → If IsValid = False:
         Assign ErrorMessage = ValidateEntityCodeUnique.ErrorMessage
         Assign SavedEntityId = NullIdentifier()
         End
  → True: continuar

Passo 3 — If: Entity.Id = NullIdentifier()
  → True (criar):
         Assign Entity.CreatedOn = CurrDateTime()
         Assign Entity.CreatedBy = GetUserId()
         Assign Entity.IsActive = True
         CreateEntity Entity
  → False (editar):
         GetEntityById (Aggregate, filtro Entity.Id = InputEntity.Id, Max.Records = 1)
         Assign campos editáveis do input para o registo obtido
         Assign Entity.UpdatedOn = CurrDateTime()
         Assign Entity.UpdatedBy = GetUserId()
         UpdateEntity Entity

Passo 4 — Assign SavedEntityId = Entity.Id
           Assign ErrorMessage = ""
           End
```

### 6.8. Padrão para `Change<Entity>Status`

```
Passo 1 — GetEntityById (Aggregate, filtro <Entity>.Id = InputId, Max.Records = 1)

Passo 2 — If: GetEntity.List.Empty
  → True: Assign ErrorMessage = "<Entidade> não encontrada."
          End

Passo 3 — Assign:
  - <Entity>.IsActive = NewIsActive
  - <Entity>.UpdatedOn = CurrDateTime()
  - <Entity>.UpdatedBy = GetUserId()

Passo 4 — UpdateEntity <Entity>

Passo 5 — Assign ErrorMessage = ""
           End
```

---

## 7. Configuração de Aggregates — Detalhes Obrigatórios

Sempre que o plano mencionar um Aggregate, documentar **todos** estes campos:

### 7.1. Formato de documentação

```markdown
**Aggregate: `<NomeDoAggregate>`**
- Sources: `<Entity1>` (Left Join `<Entity2>` se aplicável)
- Filters: `<expressão exacta do filtro>`
- Max.Records: `<número>` — "<justificação>"
- Sorting: `<Entity>.<Atributo>` Ascending/Descending
- Calculated Attributes: (se aplicável)
```

### 7.2. Regras de Max.Records

| Contexto | Max.Records | Justificação |
|----------|-------------|--------------|
| Get por Id (detalhe/validação) | `1` | Só se espera 1 registo |
| Lista paginada | `50` ou `100` | Definir paginação na UI |
| Picker / Dropdown (entidades ativas) | `100` ou mais | Limite prático; filtrar por `IsActive = True` |
| Validação de unicidade | `1` | Verificar se já existe pelo menos 1 |
| **NUNCA** | Ilimitado | Evitar trazer toda a tabela |

### 7.3. Filtros padrão

- Em listas de consulta, incluir `<Entity>.IsActive = True` por defeito (a menos que se pretenda mostrar inativos com filtro)
- Em pickers/dropdowns de catálogo: `<Entity>.IsActive = True` sempre
- Documentar expressões exactas: `Trim(SearchText) = "" or <Entity>.Name like "%" + Trim(SearchText) + "%"`

### 7.4. Ordenação

- Definir **sempre** `Order By` explícito nos Aggregates
- Documentar o critério esperado: por Nome, Código, Data de criação, etc.
- Formato: `<Entity>.<Atributo> Ascending` ou `Descending`

---

## 8. Screens — Padrões de Documentação

### 8.1. Informação obrigatória por Screen

Para cada Screen, o plano deve documentar:

```markdown
**Screen: `<NomeDaScreen>`**
- Tipo: List / Detail / Empty
- Módulo: `<módulo>`
- Description (EN): "<descrição curta>"
- Roles: `<Role1>`, `<Role2>`
- Input Parameters: (se aplicável)
```

### 8.2. Screen de Lista — Padrão

#### Variáveis locais (Structure de filtros)

Criar uma Structure `<Entity>_List_Vars` com:

| Atributo | Tipo | Descrição |
|----------|------|-----------|
| `SearchText` | Text | Texto livre de pesquisa |
| `StatusFilter` | `<StatusEntity> Identifier` | Filtro por estado |
| `StartIndex` | Integer | Início da paginação |
| `MaxRecords` | Integer | Registos por página (default: 50) |

Criar Local Variable `ListVars` do tipo `<Entity>_List_Vars`.

#### Aggregate principal

```markdown
**Aggregate: `Get<Entity>List`**
- Sources: `<Entity>`
- Filters:
  - `<Entity>.IsActive = True` (ou conforme filtro StatusFilter)
  - `Trim(ListVars.SearchText) = "" or <Entity>.Name like "%" + Trim(ListVars.SearchText) + "%"`
- Max.Records: `ListVars.MaxRecords` ou `50`
- Sorting: `<Entity>.Name Ascending`
```

#### Screen Actions

| Screen Action | Trigger | Lógica |
|---------------|---------|--------|
| `Filter<Entity>_Action` | Botão "Aplicar Filtros" / OnChange | Refresh do Aggregate `Get<Entity>List` |
| `ClearFilters_Action` | Botão "Limpar" | Reset de `ListVars` → Refresh do Aggregate |
| `New<Entity>_Action` | Botão "Novo" | Navegação para `<Entity>Detail` com parâmetro vazio |

### 8.3. Screen de Detalhe (Create/Edit) — Padrão

#### Input Parameters

| Parâmetro | Tipo | Default | Descrição |
|-----------|------|---------|-----------|
| `<Entity>Guid` | Text | `""` | GUID para edição; vazio para criação |

Ou, se não houver GUID:

| Parâmetro | Tipo | Default | Descrição |
|-----------|------|---------|-----------|
| `<Entity>Id` | `<Entity> Identifier` | `NullIdentifier()` | Id para edição; NullIdentifier para criação |

#### Aggregate de carregamento

```markdown
**Aggregate: `Get<Entity>ByGuid`** (ou `Get<Entity>ById`)
- Sources: `<Entity>`
- Filters: `Trim(GuidParam) <> "" and <Entity>.Guid = Trim(GuidParam)`
  (ou `<Entity>.Id = <Entity>Id` para versão com Id)
- Max.Records: `1`
```

- Em **criação** (parâmetro vazio): o filtro não encontra registos e o Form trabalha com um novo registo em branco
- Em **edição** (parâmetro preenchido): o Aggregate carrega o registo existente

#### Form — Source Record

Definir a propriedade **Source Record** do Form como:
`Get<Entity>ByGuid.List.Current.<Entity>` (ou equivalente para Id)

#### Título dinâmico

Usar Expression: `If(<Entity>Guid = "", "Nova <Entidade>", "Editar <Entidade>")`
(ou equivalente com `<Entity>Id = NullIdentifier()`)

#### Campos imutáveis em edição

Se um campo (ex.: `Code`) é imutável após criação, definir a propriedade **Read Only** do input:
- Expressão: `<Entity>Guid <> ""` (ou `Get<Entity>ById.List.Current.<Entity>.Id <> NullIdentifier()`)

#### Screen Action de Save

```markdown
**Screen Action: `Save<Entity>_Action`**
Trigger: Botão "Guardar"

Passo 1 — If: Form.Valid = False
  → True: Feedback Message (Type = Error): "Por favor, preencha os campos obrigatórios."
          End

Passo 2 — Chamar Server Action `<Entity>_CreateOrUpdate`
  Input: registo atual do Form (Get<Entity>ByGuid.List.Current.<Entity>)

Passo 3 — If: <Entity>_CreateOrUpdate.ErrorMessage <> ""
  → True: Feedback Message (Type = Error): ErrorMessage
          End (não navegar)

Passo 4 — Feedback Message (Type = Success): "<Entidade> guardada com sucesso."
           Navigate to <Entity>List
```

#### (Opcional) Padrão avançado com variável local e `IsLoaded`

Quando o Aggregate pode ser refetchado com frequência:
- Local Variable `<Entity>Record` (`<Entity> Record`) para bind do Form
- Local Variable `Is<Entity>Loaded : Boolean` (default `False`)
- No `OnAfterFetch` do Aggregate:
  - If: `GuidParam <> "" and not Get<Entity>ByGuid.List.Empty and not Is<Entity>Loaded`
  - Assign: `<Entity>Record = Get<Entity>ByGuid.List.Current` e `Is<Entity>Loaded = True`
- Neste caso, o Form liga-se à variável `<Entity>Record`

#### (Opcional) Proteção contra duplo clique

- Local Variable `IsSaving : Boolean` (default `False`)
- Botão Guardar: `Enabled = not IsSaving`
- No início de `Save<Entity>_Action`: `Assign IsSaving = True`
- No final (sucesso ou erro): `Assign IsSaving = False`

---

## 9. Boas Práticas Obrigatórias no Plano

### 9.1. Segurança e Roles

- **Todas as Screens** devem ter Roles configuradas — documentar explicitamente quais
- Antes de criar uma nova Role, verificar se já existe no módulo ou num módulo central de roles
- Reutilizar roles existentes; evitar duplicação
- Para Server Actions sensíveis, indicar se `Public = Yes` ou internas
- Se existir lógica de autorização adicional (ex.: só ver entidades do próprio scope), descrevê-la

### 9.2. Separação BL vs UI

- **Validações de negócio e regras de consistência** → em Server Actions (módulo BL/CS)
- **Orquestração, chamadas e apresentação de mensagens** → em Screen Actions (módulo UI)
- Nunca replicar regras de negócio em Client Actions ou Screen Actions

### 9.3. Tratamento de Erros

- O padrão principal é `ErrorMessage` como Output da Server Action (não User Exceptions) para erros de validação de negócio
- Para erros técnicos (timeout, erro externo): documentar se se usa logging global ou captura de exceções específica
- Nunca ignorar exceções silenciosamente

### 9.4. Performance

- [ ] Aggregates com `Max.Records` definido — **sempre**
- [ ] Sem Aggregates dentro de ciclos (`For Each`) — usar Join
- [ ] Índices nas colunas de filtro frequentes
- [ ] Filtrar no Aggregate, não depois em lógica
- [ ] Usar `Calculated Attributes` no Aggregate em vez de lógica posterior
- [ ] Server Actions pequenas e focadas (single responsibility)
- [ ] Preferir Aggregates a SQL queries

### 9.5. Dependências entre módulos

Quando uma tarefa requer entidades ou actions de outro módulo:
1. Documentar explicitamente: "Manage Dependencies (Ctrl+Q) → procurar `<módulo>` → selecionar `<Entity/Action>` → OK"
2. Listar todas as dependências num bloco dedicado no início do plano

---

## 10. Diagramas PlantUML — Referência no Plano

Para cada Server Action de negócio relevante, o plano deve referenciar (ou incluir) um diagrama PlantUML.

> **IMPORTANTE:** Para a criação dos diagramas PlantUML, usar obrigatoriamente a skill **`plantuml-diagrams`** (`.claude/skills/plantuml-diagrams/SKILL.md`). Essa skill centraliza todas as regras de sintaxe, formatação, tipos de diagrama e padrões específicos para fluxos de Server/Client Actions OutSystems. **Não duplicar regras de PlantUML neste ficheiro** — consultar sempre a skill como fonte de verdade.

### 10.1. Nomenclatura de ficheiros

- Nome: `<US>-diagram-<ActionName>.puml`
  - Ex.: `5-1-diagram-QcStore_CreateOrUpdate.puml`
- Um diagrama por ficheiro
- Localização: pasta `docs/outputs/`

### 10.2. Referência no plano

Incluir uma linha:
> **Diagrama de lógica (PlantUML):** ver ficheiro `<nome>.puml` (fluxo correspondente à action `<ActionName>`).

### 10.3. Conteúdo dos diagramas

O conteúdo e formatação dos diagramas é definido pela skill `plantuml-diagrams`. O plano deve apenas garantir que:

- As **condições textuais** nos diagramas usam as mesmas expressões exactas descritas na lógica da action (secção 6), ex.: `Trim(Field) = ""`, `Id = NullIdentifier()`
- As **mensagens de erro** nos diagramas são em português e iguais às do plano
- Os **nomes de actions** nos diagramas correspondem aos nomes definidos no plano

---

## 11. Labels e Mensagens de UI (PT)

Sempre que o plano envolver textos visíveis ao utilizador, incluir uma secção com:

### 11.1. Formato

```markdown
### Labels e Mensagens
| Elemento | Texto (PT) | Contexto |
|----------|-----------|----------|
| Título de página | "Gestão de Lojas" | Screen StoreList |
| Label de campo | "Nome da Loja" | Input StoreName_Input |
| Botão | "Guardar" | Button Save_Button |
| Botão | "Cancelar" | Button Cancel_Button |
| Feedback sucesso | "Loja guardada com sucesso." | Save_Action, sucesso |
| Feedback erro | "Por favor, preencha todos os campos obrigatórios." | Save_Action, Form inválido |
| ErrorMessage (server) | "O código da loja já existe." | ValidateStoreCodeUnique |
```

### 11.2. Regras

- Labels, placeholders, tooltips, mensagens de erro/sucesso: **sempre em Português**
- Nomes técnicos (nomes de entities, actions, atributos, variables): **sempre em Inglês**
- Não usar placeholders vagos ("TODO: mensagem") — escrever sempre o texto final

---

## 12. Traduções e Internacionalização (es-ES / pt-PT)

O SmartInterview suporta **es-ES** e **pt-PT**. Sempre que uma tarefa de implementação envolva textos visíveis ao utilizador, incluir obrigatoriamente uma sub-tarefa de tradução.

### 12.1. Textos que Requerem Tradução
- Mensagens de erro em User Exceptions e Feedback Messages
- Labels de widgets (Text, Button, Link)
- Placeholders de inputs
- Títulos de ecrãs e secções
- Tooltips
- Mensagens de confirmação
- Textos em notificações (Feedback Messages)

### 12.2. Processo de Tradução

**Opção A — Export/Import Language Resources (Traditional Web Apps)**

1. Service Studio → menu **Module** → **Export** → **Language Resources** → selecionar o módulo
2. Abre-se um ficheiro **Excel** com colunas: Key, Original (texto base), es-ES, pt-PT
3. Localizar as strings novas ou alteradas (procurar pela key ou texto original)
4. Preencher as colunas **es-ES** e **pt-PT** com as traduções
5. Service Studio → menu **Module** → **Import** → **Language Resources** → selecionar o Excel atualizado
6. **Publicar** o módulo e testar a aplicação em cada locale

**Opção B — Translation Editor (Reactive Web / Mobile Apps)**

1. Aba **Data** → expandir **Multilingual Locales** → right-click → **Add Locale** → selecionar o locale (ex: pt-PT)
2. Abre-se o **Translation Editor** integrado no Service Studio
3. Na lista **Behavior**, selecionar **Translate** para ver todos os textos traduzíveis
4. Preencher a coluna **Translation in (locale)** com a tradução de cada texto
5. Clicar **Done** quando terminado
6. Repetir para cada locale adicional (ex: es-ES)
7. **Publicar** o módulo e testar

### 12.3. Formato da Tabela de Traduções no Plano

Sempre que existam textos a traduzir, incluir esta tabela no plano:

```markdown
### Traduções
| Texto Original | es-ES | pt-PT | Contexto |
|----------------|-------|-------|----------|
| [texto base] | [tradução espanhol] | [tradução português] | [ecrã/widget/exception onde é usado] |
```

Seguido do processo aplicável:
> Processo: Module → Export → Language Resources → traduzir Excel → Import → publicar → validar em cada locale.

---

## 13. Formato das Tarefas no Plano de Implementação

### 13.1. Estrutura geral do plano

Cada plano de implementação deve seguir esta estrutura:

```markdown
# Plano de Implementação — <Título da US / Epic>

## Contexto
<2–3 frases sobre o objetivo de negócio>

## Módulos Envolvidos
- `<Módulo1>` — <papel>
- `<Módulo2>` — <papel>

## Dependências de Módulos (Manage Dependencies)
| Módulo Origem | Elemento | Tipo |
|---------------|----------|------|
| <módulo> | <Entity/Action> | Entity / Server Action / Structure |

## Entidades e Ações Envolvidas
(secções 4 e 5 deste guia)

## Lógica das Ações
(secção 6 deste guia)

## Screens
(secção 8 deste guia)

## Labels e Mensagens
(secção 11 deste guia)

## Traduções
(secção 12 deste guia)

## Diagramas
(secção 10 deste guia)

## Tabela de Tarefas de Implementação
(formato da secção 13.2)

## Checklist Final
(secção 14 deste guia)
```

### 13.2. Formato da tabela de tarefas

Cada tarefa deve seguir este formato:

```markdown
| # | Tarefa | Tipo | Passos em Service Studio | Dependências | Complexidade |
|---|--------|------|--------------------------|--------------|--------------|
| 1 | [descrição curta] | Entity/Action/Screen/Aggregate/Tradução | 1. [passo] 2. [passo] 3. [passo] | — | Baixa/Média/Alta |
```

### 13.3. Regras para as Tarefas

- A coluna **Passos em Service Studio** deve conter passos numerados com **navegação real** (abas, menus, right-clicks) e **valores exactos** (nomes, tipos, expressões)
- A coluna **Tipo** usa: Entity, Server Action, Client Action, Screen Action, Aggregate, Data Action, Screen, Block, Role, Index, Structure, Tradução, Dependência, Deploy
- **Dependências** referenciam o número (#) de tarefas anteriores, ou "—"
- **Complexidade**: Baixa (~15min), Média (~30-60min), Alta (~1-2h+)
- Tarefas de tradução: separadas quando envolvem mais de 2 textos
- A **última tarefa** deve ser sempre **Publicar e Testar**
- Os passos devem ser suficientemente detalhados para que **alguém que nunca usou OutSystems** consiga seguir (incluir o que clicar, onde navegar, que valores preencher)

### 13.4. Exemplo detalhado

| # | Tarefa | Tipo | Passos em Service Studio | Dependências | Complexidade |
|---|--------|------|--------------------------|--------------|--------------|
| 1 | Adicionar dependência do módulo System | Dependência | 1. Menu → Manage Dependencies (Ctrl+Q) 2. Pesquisar "System" 3. Expandir → selecionar `GenerateGuid` 4. OK | — | Baixa |
| 2 | Criar Entity QcStore | Entity | 1. Aba Data → right-click Entities → Add Entity → Nome: `QcStore` 2. Adicionar atributos: `StoreName` (Text 200, Mandatory), `StoreCode` (Text 20, Mandatory), `IsActive` (Boolean, Default: True), `Guid` (Text 36), `CreatedOn` (Date Time), `CreatedBy` (User Identifier), `UpdatedOn` (Date Time), `UpdatedBy` (User Identifier) 3. Right-click Indexes → Add Index → Nome: `Idx_QcStore_Code`, Atributo: `StoreCode`, Unique: Yes 4. Add Index → Nome: `Idx_QcStore_Guid`, Atributo: `Guid`, Unique: Yes | 1 | Média |
| 3 | Criar Server Action ValidateStoreCodeUnique | Server Action | 1. Aba Logic → right-click Server Actions → Add Server Action → Nome: `ValidateStoreCodeUnique` 2. Adicionar Inputs: `StoreCode` (Text), `StoreId` (QcStore Identifier) 3. Adicionar Outputs: `IsValid` (Boolean), `ErrorMessage` (Text) 4. No fluxo: arrastar Aggregate → Source: `QcStore` → Filters: `QcStore.StoreCode = StoreCode and QcStore.Id <> StoreId and QcStore.IsActive = True` → Max.Records: `1` 5. Arrastar If → Condição: `not GetStores.List.Empty` → True: Assign `IsValid = False`, `ErrorMessage = "O código da loja já existe."` → False: Assign `IsValid = True`, `ErrorMessage = ""` | 2 | Média |
| 4 | Criar Server Action QcStore_CreateOrUpdate | Server Action | 1. Aba Logic → right-click Server Actions → Add Server Action → Nome: `QcStore_CreateOrUpdate`, Public: Yes, Description: "Creates or updates a store record with validation." 2. Inputs: `Store` (QcStore Record) 3. Outputs: `SavedStoreId` (QcStore Identifier), `ErrorMessage` (Text) 4. Fluxo — ver lógica completa na secção "Lógica das Ações" e diagrama `5-1-diagram-QcStore_CreateOrUpdate.puml` | 2, 3 | Alta |
| 5 | Criar Screen StoreList | Screen | 1. Aba Interface → right-click → Add Screen → Nome: `StoreList` → Roles: `QC_Backoffice` 2. Criar Structure `Stores_List_Vars` (Aba Data → Structures → Add Structure) com atributos: `SearchText` (Text), `StatusFilter` (Boolean), `StartIndex` (Integer, default 0), `MaxRecords` (Integer, default 50) 3. Criar Local Variable `ListVars` tipo `Stores_List_Vars` 4. Criar Aggregate `GetStoreList`: Source `QcStore`, Filters: `QcStore.IsActive = True` e `Trim(ListVars.SearchText) = "" or QcStore.StoreName like "%" + Trim(ListVars.SearchText) + "%"`, Max.Records: `50`, Sort: `QcStore.StoreName Ascending` 5. Construir UI: Container `Filters_Container` com Input `SearchText_Input` (bind: `ListVars.SearchText`) + Button `ApplyFilter_Button` ("Aplicar Filtros") + Button `NewStore_Button` ("Nova Loja") → Table `Stores_Table` com colunas Nome, Código, Estado | 4 | Alta |
| 6 | Criar Screen StoreDetail | Screen | 1. Aba Interface → right-click → Add Screen → Nome: `StoreDetail` → Roles: `QC_Backoffice` 2. Input Parameter: `StoreGuid` (Text, default `""`) 3. Aggregate `GetStoreByGuid`: Source `QcStore`, Filter: `Trim(StoreGuid) <> "" and QcStore.Guid = Trim(StoreGuid)`, Max.Records: `1` 4. Form com Source Record: `GetStoreByGuid.List.Current.QcStore` 5. Inputs: `StoreName_Input` (Mandatory), `StoreCode_Input` (Mandatory, ReadOnly: `StoreGuid <> ""`), `IsActive_Input` 6. Título dinâmico: Expression `If(StoreGuid = "", "Nova Loja", "Editar Loja")` 7. Screen Action `SaveStore_Action` — ver padrão na secção 8.3 | 4 | Alta |
| 7 | Traduzir novos textos | Tradução | 1. Module → Export → Language Resources 2. Traduzir strings no Excel (ver tabela de traduções) 3. Module → Import → Language Resources 4. Publicar e validar em cada locale | 5, 6 | Baixa |
| 8 | Publicar e Testar | Deploy | 1. 1-Click Publish 2. Testar criação de loja nova 3. Testar edição de loja existente 4. Testar validação de código duplicado 5. Testar filtros na lista 6. Testar em es-ES e pt-PT | 7 | Baixa |

---

## 14. Checklist Final do Plano

Antes de considerar o plano pronto, verificar:

- [ ] Todas as entidades e actions seguem as naming conventions (secção 3)
- [ ] Todas as condições usam `Trim()` para Text e `NullIdentifier()` para Identifiers
- [ ] Novo vs edição é sempre `Entity.Id = NullIdentifier()` / `<> NullIdentifier()` (sem `IsNew`)
- [ ] Para cada Server Action existe o contrato completo (inputs, outputs, tipos, descrições)
- [ ] A lógica de cada action está descrita passo-a-passo com expressões exactas
- [ ] Para cada Aggregate: Sources, Filters (expressões exactas), Max.Records, Sorting documentados
- [ ] Para cada Screen: tipo, roles, input parameters, aggregates, variáveis locais, screen actions documentados
- [ ] Nomes de widgets são descritivos (sem `Button1`, `Container3`)
- [ ] Existe referência a diagrama PlantUML para cada action de negócio relevante
- [ ] As `ErrorMessage` estão em PT e são coerentes entre lógica da action e UI
- [ ] Nomes de ações, variáveis e parâmetros estão em EN e são consistentes
- [ ] Não existem variáveis locais criadas e nunca usadas
- [ ] Todas as Screens têm Roles configuradas
- [ ] Dependências entre módulos estão documentadas (Manage Dependencies)
- [ ] Tabela de traduções incluída com textos finais (sem placeholders)
- [ ] Tabela de labels e mensagens de UI incluída
- [ ] Atributos de auditoria (`CreatedOn`, `CreatedBy`, `UpdatedOn`, `UpdatedBy`) presentes em entidades de negócio
- [ ] Nível de detalhe é **ultra completo**: um developer júnior (ou alguém sem experiência OutSystems) consegue implementar apenas com base neste plano
