---
name: outsystems-module-reader
description: "Leitura e navegação de módulos OutSystems exportados em XML (OML). Usar quando: extrair informação de entities, actions, screens, structures, roles, queries, traduções ou qualquer construto de um módulo OutSystems."
argument-hint: "Descreve o que procuras no módulo (entity, action, screen, etc.)"
---

# Leitura de Módulos OutSystems (XML/OML)

## Quando Usar

- Extrair informação sobre entities, atributos, relações e índices
- Localizar Server Actions, Client Actions e os seus parâmetros
- Analisar screens, blocks e fluxos de UI
- Consultar Aggregates, SQL queries e filtros
- Verificar Structures, Roles, Static Entities, Session Variables
- Mapear dependências e referências entre módulos

## Formato dos Ficheiros

Os módulos OutSystems são exportados como XML com a extensão `.xml` ou `.oml`. O elemento raiz é `<OML>` e contém toda a definição do módulo.

## Estrutura de Alto Nível

O módulo define-se dentro de `<ESpace>` com as seguintes secções principais:

| Secção XML | Conteúdo |
|------------|----------|
| `Entities` | Definição de tabelas (entities, atributos, FKs, índices, static records) |
| `Structures` | Tipos de dados custom (DTOs, records compostos) |
| `UserActions` | Server Actions (lógica de negócio server-side) |
| `ClientActionFlows` | Client Actions (lógica client-side) |
| `WebFlows` | Web Screens e flows de navegação |
| `NRWebFlows` | Flows nativos/mobile |
| `Roles` | Roles de permissão definidas no módulo |
| `SystemRoles` | Roles built-in (Anonymous, Registered) |
| `SessionVariables` | Variáveis de sessão |
| `ClientVariables` | Variáveis de cliente |
| `SiteProperties` | Propriedades de configuração |
| `Timers` | Timers/jobs agendados |
| `WebServices` | Definições SOAP |
| `WebReferences` | Referências a serviços externos |
| `ServiceAPIMethods` | REST/SOAP API methods expostos |
| `Processes` | Processos background (BPT) |

### Módulo Principal vs Módulo _CS

- **Módulo principal** (`.xml`): Contém entities, server actions, web screens, roles, structures
- **Módulo `_CS`** (client-side): Contém client actions, client variables, lógica de UI client-side
- Ambos partilham referências às mesmas entities e structures

## Como Navegar no XML

### Localizar o Módulo

```
<OML>
  <ESpace Key="..." Name="NomeDoModulo" ...>
    <!-- Todo o conteúdo do módulo -->
  </ESpace>
</OML>
```

Atributos úteis do `<ESpace>`:
- `Name` — Nome do módulo
- `GlobalErrorHandler` — Referência ao flow de tratamento de erros global
- `DefaultTheme` — Tema CSS aplicado
- `MandatoryValidatorMsg`, `IntegerValidatorMsg` — Mensagens de validação padrão

### Localizar Entities

Pesquisar por `<Entity ` dentro de `<Entities>`.

**Atributos importantes do `<Entity>`:**
- `Key` — Identificador único (hash base64)
- `Name` ou inferido do `PrettyName` — Nome da entity
- `PrettyName` / `PrettyNamePlural` — Nomes de apresentação
- `IsStaticEntity="Yes|No"` — Se é tabela de lookup
- `UseTranslations="Yes"` — Se suporta traduções
- `Identifier` — Referência ao atributo de chave primária
- `Description` — Documentação

**Atributos da Entity (`<EntityAttribute>`):**
```xml
<EntityAttribute Key="..." Name="NomeAtributo" Type="..." IsMandatory="Yes|No">
  <TextResources><!-- Traduções --></TextResources>
</EntityAttribute>
```

**Padrões de Tipo (`Type`):**
| Padrão | Significado |
|--------|-------------|
| `%oD0fxvc7hUOX_305zIXIlg` | Boolean |
| `%uROOBXPvQEyU76NWO+1uxQ` | Text |
| `Entity:/Entities.xxxxx` | Foreign Key para entity local |
| `ReferenceEntity:/References.xxxxx/ReferenceEntities.yyyyy` | FK para entity de outro módulo |
| `EntityIdentifierType:/Entities.xxxxx/IdentifierType` | Tipo do PK de uma entity |

**Foreign Keys (`<ForeignKeys>`):**
```xml
<ForeignKey Name="FK_NomeRelacao"
            OriginEntity="Entity:/Entities.xxxxx"
            TargetEntity="Entity:/Entities.yyyyy">
</ForeignKey>
```

**Índices (`<Indices>`):**
```xml
<Index Name="Index1" Unique="No">
  <IndexAttribute Name="NomeColuna"></IndexAttribute>
</Index>
```

**Static Records (para Static Entities):**
```xml
<StaticRecords>
  <StaticRecord Key="...">
    <AttributeValues>
      <StaticRecordAttributeValue Name="Id">
        <Value><ParsedExpression>1</ParsedExpression></Value>
      </StaticRecordAttributeValue>
      <StaticRecordAttributeValue Name="Label">
        <Value><ParsedExpression>"Valor"</ParsedExpression></Value>
      </StaticRecordAttributeValue>
    </AttributeValues>
  </StaticRecord>
</StaticRecords>
```

### Localizar Server Actions

Pesquisar por `<UserAction ` dentro de `<UserActions>`.

```xml
<UserAction Key="..." Name="NomeDaAction" Description="...">
  <InputParameters Count="N">
    <Variables.GenericInputParameter Key="..." Name="NomeParam" Type="..." Default="">
    </Variables.GenericInputParameter>
  </InputParameters>
  <OutputParameters Count="N">
    <Variables.GenericOutputParameter Key="..." Name="NomeParam" Type="...">
    </Variables.GenericOutputParameter>
  </OutputParameters>
  <Flows>
    <!-- Nós do fluxo lógico -->
  </Flows>
</UserAction>
```

### Localizar Client Actions

Pesquisar por `<ClientActionFlow ` dentro de `<ClientActionFlows>` (tipicamente no módulo `_CS`).

```xml
<ClientActionFlow Key="..." Name="OnEventoAction">
  <InputParameters Count="N">...</InputParameters>
  <OutputParameters Count="N">...</OutputParameters>
  <!-- Fluxo client-side -->
</ClientActionFlow>
```

### Localizar Screens

Pesquisar por `WebScreens` dentro de `<WebFlows>`. Os screens referenciam:
- Widgets e layouts
- Data sources (Aggregates, Data Actions)
- Screen Actions (lógica de ecrã)
- `DefaultTheme` para styling

### Localizar SQL Queries / Aggregates

Pesquisar por `<SQL>` ou `<ParsedSQLExpression>`.

```xml
<SQL>
  <ParsedSQLExpression>
    <Unbound SQLText="SELECT"></Unbound>
    <Attribute Ref="..." HasBrackets="Yes">
      <Entity Ref="..."></Entity>
    </Attribute>
    <Unbound SQLText="FROM"></Unbound>
    <Unbound SQLText="WHERE"></Unbound>
    <Parameter Ref="Variables.AdvancedQueryParameter:^/QueryParameters.xxxxx"></Parameter>
  </ParsedSQLExpression>
</SQL>
<QueryParameters Count="N">
  <Variables.AdvancedQueryParameter Key="..." Name="NomeParam" Type="..." ExpandInline="Yes|No">
  </Variables.AdvancedQueryParameter>
</QueryParameters>
```

Nota: `ExpandInline="Yes"` significa que o parâmetro é inserido diretamente no SQL (cuidado com SQL injection — usar apenas para nomes de colunas/tabelas dinâmicas, nunca para valores).

### Localizar Structures

Pesquisar por `<Structure ` dentro de `<Structures>`.

```xml
<Structure Key="..." Name="NomeStructure" Description="...">
  <Attributes Count="N">
    <StructureAttribute Key="..." Name="NomeAtributo" Type="...">
    </StructureAttribute>
  </Attributes>
</Structure>
```

### Localizar Roles

Pesquisar por `<Role ` dentro de `<Roles>`.

```xml
<Role Key="..." Name="NomeRole" Description="...">
</Role>
```

System Roles (Anonymous, Registered) estão em `<SystemRoles>`.

### Localizar Traduções

Traduções aparecem em `<TextResources>` dentro de atributos de entities e widgets.

## Estratégias de Pesquisa

### Para encontrar uma Entity específica
```
Pesquisar: PrettyName="NomeDaEntity"
Ou: Name seguido do nome da entity dentro de <Entity
```

### Para encontrar Actions relacionadas a uma Entity
```
Pesquisar: Name="NomeDaEntity" dentro de <UserAction
Ou: o nome da entity dentro de nomes de actions (ex: "Interview" para encontrar InterviewCreate, InterviewUpdate, etc.)
```

### Para mapear relações entre Entities
```
Pesquisar: Type="Entity:/Entities. dentro de <EntityAttribute
Cada match é uma Foreign Key para outra entity
```

### Para encontrar lógica de validação
```
Pesquisar: Validate dentro de nomes de UserAction
Ou: UserException dentro de flows
```

### Para encontrar Aggregates de um ecrã
```
Localizar o screen pelo nome, depois pesquisar <SQL> ou Aggregate dentro do mesmo bloco
```

## Estrutura de Fragmentos (`eSpaceFragment`)

O XML do módulo é composto por `<eSpaceFragment>` — blocos auto-contidos que agrupam elementos por tipo e por action/screen. Cada fragmento tem um `FragmentName` que identifica o seu conteúdo.

### Padrões de FragmentName

| Padrão | Conteúdo |
|--------|----------|
| `Entities` | Todas as definições de entities |
| `Structures` | Todas as structures |
| `UserActions` | Headers de Server Actions (parâmetros, variáveis locais) — **sem nós de fluxo** |
| `UserActions#<ActionKey>` | Header de uma action específica (quando fragmentada) |
| `NodesNotShownInESpaceTree#<ActionKey>` | **Nós de fluxo** de uma action específica (a lógica real) |
| `NodesShownInESpaceTree#<ActionKey>` | Nós visíveis na árvore do Service Studio |
| `WebFlows` | Screens e UI flows |
| `ClientActionFlows` | Client Actions |
| `AnonymousStructures` | Structures anónimas geradas automaticamente (para Aggregates, etc.) |

### Localizar a Lógica de uma Server Action

A definição de uma Server Action está dividida em **dois fragmentos separados**:

1. **Header** (parâmetros + variáveis locais): Em `UserActions` ou `UserActions#<FolderKey>`
   - Contém: `InputParameters`, `OutputParameters`, `LocalVariables`
   - Tag: `<Flows.UserAction>` ou `<Flows.UserActionInsideFolder>`
   - O atributo `Key` identifica a action

2. **Flow nodes** (lógica): Em `NodesNotShownInESpaceTree#<ActionKey>`
   - Contém: `Nodes.Start`, `Nodes.End`, `Nodes.If`, `Nodes.Assign`, `Nodes.ExecuteAction`, `Nodes.DataSet`, `Nodes.AdvancedQuery`, `Nodes.ForEach`, `Nodes.Switch`, `Nodes.RaiseError`
   - **NOTA:** Nós `Nodes.DataSet` usam o **nome do Aggregate como tag XML** (ex: `<GetCandidateProcessById Key="...">`), não `<Nodes.DataSet Name="...">`. O closing tag é `</NomeDoAggregate>`.
   - Cada nó tem coordenadas `X`, `Y` que indicam posição no canvas
   - Links entre nós definem o fluxo (ver secção "Estrutura de Links" abaixo)

**Procedimento para extrair uma action completa:**
1. Pesquisar `Name="NomeDaAction"` no XML para encontrar o header
2. Anotar o `Key` da action (ex: `Key="F+1w3ikmxUO+tpJxRl3QoA"`)
3. Pesquisar `FragmentName="NodesNotShownInESpaceTree#<Key>"` para encontrar os flow nodes
4. Extrair o conteúdo completo desse fragmento até `</eSpaceFragment>`

### Tipos de Nós de Fluxo

| Nó XML | Construto OutSystems | Informação chave |
|--------|---------------------|------------------|
| `Nodes.Start` | Início do fluxo | Link inicial para o primeiro nó |
| `Nodes.End` | Fim do fluxo | Sem links de saída |
| `Nodes.If` | Decisão condicional | `Label` = nome, `<Condition>` = expressão, `Links.True` / `Links.False` |
| `Nodes.Switch` | Switch/Case | `Links.Condition` (múltiplos), `Links.Otherwise` |
| `Nodes.Assign` | Atribuição de variáveis | `<Assignments>` com pares `<Variable>` / `<Value>` |
| `Nodes.ExecuteAction` | Chamada a outra Action | `Action` = referência à action chamada, `CustomName` = alias, `<Arguments>` |
| `Nodes.DataSet` | Aggregate (query visual) | `Name` = nome do aggregate, `<Filters>`, `<Sorts>`, `<Sources>` |
| `Nodes.AdvancedQuery` | SQL Query | `Name` = nome, `<SQL><ParsedSQLExpression>` = query, `<QueryParameters>` |
| `Nodes.ForEach` | Ciclo For Each | `<Links.Cycle>` = corpo do ciclo, `<Links.Sequence>` = saída |
| `Nodes.RaiseError` | Lançar exceção | `Exception` = tipo, `<Message>` = texto do erro |

### Estrutura de Links entre Nós

Cada nó contém os seus links de saída dentro de um container `<Links Count="N">`:

```xml
<Nodes.Start Key="abc">
  <Links Count="1">
    <Links.Sequence Key="def" TargetNode="Nodes.DataSet:^/^/NodesNotShownInESpaceTree.KEY_DO_ALVO">
    </Links.Sequence>
  </Links>
</Nodes.Start>
```

**Formato do `TargetNode`:** `TipoDoNó:^/^/NodesNotShownInESpaceTree.KEY_COMPLETO_DO_NÓ`

- Para extrair a Key do alvo: pegar na parte após o último `.` no path
- Exemplo: `Nodes.If:^/^/NodesNotShownInESpaceTree.5HdYFVBTbk+sMeO98LuZlg` → Key = `5HdYFVBTbk+sMeO98LuZlg`

**Tipos de Links:**
| Link | Contexto | Significado |
|------|----------|-------------|
| `Links.Sequence` | Todos os nós | Fluxo normal (próximo nó) |
| `Links.True` | `Nodes.If` | Branch verdadeiro |
| `Links.False` | `Nodes.If` | Branch falso |
| `Links.Cycle` | `Nodes.ForEach` | Corpo do ciclo |
| `Links.Condition` | `Nodes.Switch` | Branch condicional (tem `Label` e `<Condition>`) |
| `Links.Otherwise` | `Nodes.Switch` | Branch default |

**Procedimento para reconstruir o grafo de fluxo:**
1. Extrair todos os nós com Key, Type e Label/Name
2. Para cada nó, extrair links com regex: `<(Links\.\w+)\s+Key="[^"]+"\s+TargetNode="[^.]+\.\w+:\^/\^/\w+\.([^"]+)"`
3. Construir mapa Key→Nó e resolver targets dos links
4. Seguir a partir do `Nodes.Start` para reconstruir a sequência

### Reconstruir SQL de `ParsedSQLExpression`

O SQL dentro de `<ParsedSQLExpression>` é tokenizado em elementos, **não texto plano**. Tokens (por ordem de aparecimento):

| Token XML | Significado | Exemplo |
|-----------|-------------|---------|
| `<Text SQLText="...">` | Texto SQL literal | `SELECT `, `FROM `, ` = ` |
| `<Unbound SQLText="...">` | Palavra SQL não ligada | `INNER`, `JOIN`, `ON`, `LEFT` |
| `<Entity Ref="ReferenceEntity:/.../ReferenceEntities.KEY">` | Referência a tabela | `{CandidateProcess}` |
| `<Attribute Ref=".../Attributes.KEY" HasBrackets="Yes"><Entity Ref="...">` | Referência a coluna | `{Entity}.[Column]` |
| `<Parameter Ref=".../QueryParameters.KEY">` | Parâmetro da query | `@ParamName` |

**Procedimento de reconstrução:**
1. Localizar o bloco `<ParsedSQLExpression>...</ParsedSQLExpression>` do nó
2. Construir mapa de entity Keys → Nomes (pesquisar `<ReferenceEntity Key=... Name=...>` e `<Entity Key=... PrettyName=...>`)
3. Construir mapa de attribute Keys → Nomes (pesquisar `<ReferenceEntityAttribute Key=... Name=...>` e `<EntityAttribute Key=... Name=...>`)
4. Percorrer tokens por ordem no XML e reconstruir:
   - `<Text SQLText="X">` / `<Unbound SQLText="X">` → inserir texto literal (substituir `&#xA;` por newline, `&#x9;` por tab)
   - `<Entity Ref="...KEY">` → inserir `{NomeDaEntity}` resolvido do mapa
   - `<Attribute ...HasBrackets="Yes"><Entity ...>` → inserir `{Entity}.[Attribute]` resolvido
   - `<Parameter Ref="...KEY">` → inserir `@ParamName` resolvido dos `QueryParameters`

**Regex útil para extrair tokens em ordem:**
```
(?:<Text\s+SQLText="([^"]*)")|(?:<Unbound\s+SQLText="([^"]*)")|(?:<Entity\s+Ref="[^"]+")|(?:<Attribute\s+Ref="[^"]+"[^>]*HasBrackets)|(?:<Parameter\s+Ref="[^"]+")
```

### Resolver Referências de Switch / StaticRecords

Nós `Nodes.Switch` comparam frequentemente contra valores de **Static Entities**. As condições referenciam `ReferenceStaticRecord` com o formato:

```
ReferenceStaticRecord:/References.MODULE_KEY/ReferenceEntities.ENTITY_KEY/StaticRecords.RECORD_KEY
```

**Procedimento para resolver nomes dos cases do Switch:**
1. Extrair referências `StaticRecords.KEY` dentro do bloco do Switch
2. Pesquisar `Key="RECORD_KEY"` nas referências do módulo
3. O atributo `Name` ou `OriginalName` dá o nome legível (ex: `CurrentDate`, `Image`, `Text`)
4. Se necessário, pesquisar no **módulo de origem** (CS ou outro) para encontrar o `Label` completo:
   - Localizar a Static Entity pelo `PrettyName`
   - Dentro dos `<StaticRecords>`, encontrar o record pela Key e extrair `<StaticRecordAttributeValue Name="Label">`

### Extrair Mensagens de RaiseError

O texto do erro está em `<Message><ParsedExpression><Text ... Value="mensagem">`. Usar regex:
```
Nodes\.RaiseError Key="([^"]+)".*?<Message><ParsedExpression>.*?Value="([^"]*)".*?</Message>
```

Traduções estão em `<TranslatedText Locale="es-ES" Value="...">` dentro do nó.

### Resolver Referências de Actions

Quando um `Nodes.ExecuteAction` tem `Action="Flows.UserAction:/UserActions.<Key>"`, para encontrar o nome:
1. Pesquisar `Key="<Key>"` no XML
2. Procurar o atributo `Name` no contexto envolvente (o `<Flows.UserAction>` ou `<Flows.UserActionInsideFolder>` que contém esse Key)

Para **Reference Actions** (de outros módulos), o padrão é `ReferenceAction:/References.<ModuleKey>/ReferenceActions.<ActionKey>` — pesquisar pelo `OriginalName` na secção de referências.

### Resolver Referências de Entities em Tipos

Os tipos de atributos usam hashes para tipos primitivos. Mapa completo:

| Hash | Tipo |
|------|------|
| `%oD0fxvc7hUOX_305zIXIlg` | Boolean |
| `%uROOBXPvQEyU76NWO+1uxQ` | Text |
| `%H6G+eTAigEi7LPUbg3Ey0g` | Long Integer |
| `%j2Lc0phK0kuggij4gQYfAw` | Integer |
| `%DnfdUFhShE2uIYCwnadVLQ` | Date |
| `%TI32kQokwEyLhBq6zdg2Tw` | DateTime |
| `%T8i8SBbo_EyGNoo0ssngsw` | Binary Data |
| `%AIYAbYIrH0SUg8DUlzCMjQ` | Email |
| `%uCRxZE_fNUyUSGrF0nnRIw` | Phone Number |
| `%EYiTxdlAx0OG1Vuo4D_l4A` | Currency |
| `%snOQIa2+VEi7MGyYOu7OpA` | Decimal |

### Notas sobre Performance de Leitura

- O XML pode estar **numa única linha** — não assumir que há quebras de linha
- Usar métodos de pesquisa de texto (`IndexOf`) é mais eficaz que tentar parsear todo o XML com XPath para ficheiros grandes
- Para extrair fragmentos, usar `IndexOf` para localizar o início e depois encontrar o `</eSpaceFragment>` seguinte
- Carregar o XML como `[xml]` em PowerShell funciona para navegação por XPath mas consome mais memória
- Para extrair entities e atributos, o parsing XML (`[xml]`) é mais fiável pois a estrutura é mais regular

**⚠️ Armadilha do `[xml]` parsing em PowerShell:**
- Ao usar `[xml]` para parsear o fragmento, os nós ficam acessíveis como `$frag.eSpaceFragment.ChildNodes`
- **MAS** aceder à propriedade `.Xml` ou `.OuterXml` de nós individuais pode falhar com "Cannot convert value" quando o conteúdo do nó é muito complexo (expressões XML aninhadas)
- **Solução:** Para extrair conteúdo de nós individuais, usar `IndexOf` no texto do fragmento em vez de `.OuterXml`. Exemplo: procurar `Key="abc"` e extrair até o closing tag
- O `[xml]` parsing é útil para **iterar e listar nós** (tipo, key, label), mas para **extrair conteúdo detalhado** (conditions, assignments, SQL), usar regex sobre o texto bruto
- Keys que contêm `+` causam problemas em hashtables do PowerShell — usar `IndexOf` para lookup em vez de `$hashmap[$key]`

## Precauções

- **NUNCA alterar** `Key`, `GeneralHash`, `UniqueId` ou `LastModifiedByCommand` — são metadados de controlo
- **NUNCA reformatar** o XML completo — editar apenas elementos alvo
- Os `Key` values são hashes base64 que identificam univocamente cada elemento — são referenciados por outros elementos
- Valores de `Type` que começam com `%` são tipos primitivos do OutSystems (não são corrupção)
- Referências cruzadas usam o padrão `Secção:/Path.Key` (ex: `Entity:/Entities.xxxxx`)
