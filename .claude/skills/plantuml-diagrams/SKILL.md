---
name: plantuml-diagrams
description: "Criação de diagramas PlantUML. Usar quando: gerar diagramas de sequência, classes, atividades, componentes, ER, estados, deployment, ou qualquer diagrama técnico em PlantUML."
argument-hint: "Descreve o diagrama pretendido (tipo, entidades, fluxo)"
---

# Diagramas PlantUML

## Quando Usar

- Gerar qualquer tipo de diagrama técnico em sintaxe PlantUML
- Documentar fluxos, arquitetura, modelo de dados, workflows
- Criar diagramas de sequência, classes, atividades, componentes, estados, ER, deployment

## Referência Oficial

- **Site**: https://plantuml.com
- **Guia de linguagem**: https://plantuml.com/sitemap-language-specification

## Tipos de Diagrama Suportados

| Tipo | Keyword / Sintaxe | Quando Usar |
|------|-------------------|-------------|
| Sequência | `->`, `-->`, `->>` | Interações entre atores/sistemas ao longo do tempo |
| Classes | `class`, `interface` | Modelo de dados, relações entre entidades |
| Atividades | `start`, `stop`, `:ação;` | Fluxos de trabalho, lógica de negócio, workflows |
| Componentes | `component`, `package` | Arquitetura de módulos, dependências |
| Estados | `state`, `[*]` | Máquinas de estado, workflows de status |
| ER (Entity Relationship) | `entity` | Modelo de dados relacional |
| Deployment | `node`, `artifact` | Infraestrutura, ambientes |
| Use Case | `actor`, `usecase` | Casos de uso, atores e funcionalidades |
| Objetos | `object`, `map` | Instâncias de dados, snapshots |
| Gantt | `@startgantt` | Cronogramas, planeamento de tarefas |

## Regras de Sintaxe

### Estrutura Base
Todos os diagramas devem estar envolvidos em:
```plantuml
@startuml [nome-do-diagrama]
' conteúdo do diagrama
@enduml
```

### Convenções de Estilo
- Usar `skinparam` para personalizar aparência quando necessário
- Preferir cores semânticas: `#LightBlue` para entidades, `#LightGreen` para sucesso, `#Salmon` para erro
- Usar `note` para adicionar contexto relevante
- Agrupar elementos com `package`, `rectangle` ou `together`
- Usar aliases para simplificar nomes longos: `participant "Nome Longo" as NL`

### Diagrama de Sequência
```plantuml
@startuml
actor Utilizador as U
participant "Ecrã" as S
participant "Server Action" as SA
database "Base de Dados" as DB

U -> S : Ação do utilizador
activate S
S -> SA : Chamada ao servidor
activate SA
SA -> DB : Query
DB --> SA : Resultados
SA --> S : Response
deactivate SA
S --> U : Feedback visual
deactivate S
@enduml
```

### Diagrama de Classes / Entities
```plantuml
@startuml
entity "Customer" as customer {
  *Id : Long Integer <<PK>>
  --
  *Name : Text
  Email : Email
  IsActive : Boolean
  CreatedDate : DateTime
}

entity "Order" as order {
  *Id : Long Integer <<PK>>
  --
  *CustomerId : Long Integer <<FK>>
  OrderDate : DateTime
  Status : Text
}

customer ||--o{ order : "tem"
@enduml
```

### Diagrama de Atividades
```plantuml
@startuml
start
:Receber pedido;
if (Dados válidos?) then (sim)
  :Processar pedido;
  :Guardar na base de dados;
  :Enviar confirmação;
else (não)
  :Mostrar erro de validação;
endif
stop
@enduml
```

### Diagramas de Fluxo de Server/Client Actions OutSystems

Ao criar diagramas de atividades que representam fluxos de Server Actions ou Client Actions OutSystems, aplicar as seguintes regras adicionais de detalhe:

#### Nós If — Mostrar condição completa
Nos nós do tipo `if`, incluir a **condição completa** como nota (`note`). Extrair a condição do XML (`<Condition><ParsedExpression>`) e apresentá-la de forma legível.

```plantuml
if (Certificação já existe?) then (Sim)
  note right
    **Condição:**
    GetCandidateCertifications.List.Empty
  end note
  :Processar;
else (Não)
  :Rejeitar;
endif
```

#### Nós Assign — Mostrar atribuições
Nos nós do tipo `Assign`, listar **todas as atribuições** que são feitas no nó. Usar `note` ou incluir directamente no corpo do nó.

```plantuml
:Assign;
note right
  CandidateCertificationRecord.ParameterValuesId = Input.ParameterValuesId
  CandidateCertificationRecord.BusinessAreaId = Input.BusinessArea
  CandidateCertificationRecord.CertificationValidDate = Input.CertificationValidDate
  CandidateCertificationRecord.IsActive = True
  CandidateCertificationRecord.CandidateId = Input.CandidateId
end note
```

Alternativamente, para assigns simples, incluir directamente:
```plantuml
:Assign:
**CandidateCertificationRecord**
--
.ParameterValuesId = Input.ParameterValuesId
.BusinessAreaId = Input.BusinessArea
.IsActive = True; <<#E8F5E9>>
```

#### Nós SQL Query / AdvancedQuery — Mostrar o SQL
Nos nós do tipo `AdvancedQuery` (SQL Query), apresentar o **SQL completo** reconstruído a partir do `<ParsedSQLExpression>`. Resolver referências a entities e atributos para nomes legíveis.

**IMPORTANTE:** O SQL deve ir SEMPRE num bloco `note right`, NUNCA no corpo do nó de atividade (`:...;`). Os caracteres `{` e `[` dentro de nós de atividade são interpretados como markup creole e causam erros de sintaxe. Dentro de notas, escapar com `~` (ex: `~{Entity}.~[Column]`).

```plantuml
:SQL Query
**GetFieldValueText**; <<#LightCyan>>
note right
  SELECT ~{CandidateProcess}.~[Id],
      @SQLSelectQuery
  FROM ~{CandidateProcess}
  INNER JOIN ~{ProposalTemplateField} ON ...
  INNER JOIN ~{ProposalTemplate} ON ...
  LEFT JOIN ~{ParameterTable} ON ...
  LEFT JOIN ~{Candidate} ON ...
  LEFT JOIN ~{CandidateExt} ON ...
  @SQLJoinParameterValue
  WHERE ~{CandidateProcess}.~[Id]
      = @CandidateProcessId
  --
  **Params:**
  @CandidateProcessId
  @SQLSelectQuery (ExpandInline)
end note
```

#### Nós Aggregate / DataSet — Mostrar filtros
Nos nós do tipo `DataSet` (Aggregate), apresentar a **source entity** e os **filtros** aplicados.

```plantuml
:Aggregate:
**GetCandidateCertificationsByCandidateId**
--
Source: CandidateCertifications
--
**Filtros:**
* CandidateId = Input.CandidateId
* BusinessAreaId = Input.BusinessArea
* ParameterValuesId = Input.ParameterValuesId
* IsActive = True; <<#LightBlue>>
```

#### Nós ExecuteAction — Identificar a action
Nos nós do tipo `ExecuteAction`, mostrar o **nome da action** chamada e os argumentos relevantes.

```plantuml
:ParameterValueValidate
(CertificationType);
note right
  Valida que o ParameterValuesId
  pertence à ParameterTable "CertificationType"
end note
```

#### Nós RaiseError — Mostrar mensagem e traduções
Nos nós do tipo `RaiseError`, apresentar a **mensagem de erro** e as **traduções** disponíveis. Usar `end` ou `kill` para indicar término do fluxo.

```plantuml
:Raise Exception
**GeneralException**
--
"Invalid process to generate a proposal!"
--
(es-ES) "Proceso inválido para generar una propuesta!"
(pt-PT) "Processo inválido para gerar uma proposta!"; <<#FFCDD2>>
end
```

**IMPORTANTE:** Usar `;` como terminador do nó, NUNCA `|`. O `|` é interpretado como delimitador de swimlane e causa erros de parsing.

Nota: Usar `end` (não `stop`) quando o RaiseError termina um branch alternativo dentro de um `if`. O `stop` reserva-se para o fim natural do fluxo.

#### Nós ForEach — Ciclo repeat/while
Nos nós do tipo `ForEach`, usar o padrão `repeat ... repeat while` do PlantUML:

```plantuml
repeat
  :Processar item;
repeat while (For each field) is (Cycle)
->Exit loop;
```

O label `(Cycle)` corresponde ao `Links.Cycle` e `->Exit loop` ao `Links.Sequence` de saída.

#### Nós Switch — Switch/case com expressão no label
Nos nós do tipo `Switch`, usar o padrão `switch ... case ... endswitch`. Incluir a expressão do **Switch On** directamente no label do `switch`.

**IMPORTANTE:** `note right` NÃO é suportado após `switch(...)` nem após `case(...)`. A informação do Switch On deve ir no próprio label do switch.

```plantuml
switch (Data type?\nProposalTemplateFieldTypeId)

case ( **CurrentDate** )
  :Processar data atual;
case ( **Image** )
  :Processar imagem;
case ( **Otherwise**\n//Text// )
  :Processar texto;
endswitch
```

Os cases devem ser resolvidos a partir dos `StaticRecords` referenciados nos `Links.Condition`. O case `Otherwise` corresponde ao `Links.Otherwise`.

#### If aninhados — Cadeias de decisão
Quando existem vários If encadeados (ex: formatação condicional de texto), usar `else` + `if` aninhados em vez de `elseif` para manter a correspondência exata com o fluxo OutSystems:

```plantuml
if (Is #StartDate?) then (True)
  :Formatar data de início;
else (False)
  if (Date?) then (True)
    :Formatar como data;
  else (False)
    if (Decimal?) then (True)
      :Formatar como decimal;
    else (False)
      :Valor directo;
    endif
  endif
endif
```

Evitar `elseif` do PlantUML porque:
- Não corresponde ao modelo OutSystems (cada If é um nó separado)
- Dificulta colocar notas com a condição de cada If individualmente

### Diagrama de Estados
```plantuml
@startuml
[*] --> Rascunho
Rascunho --> Submetido : Submeter
Submetido --> EmAnálise : Iniciar análise
EmAnálise --> Aprovado : Aprovar
EmAnálise --> Rejeitado : Rejeitar
Aprovado --> Concluído : Concluir
Rejeitado --> [*]
Concluído --> [*]
@enduml
```

### Diagrama de Componentes
```plantuml
@startuml
package "End-User Layer" {
  [Ecrãs de UI]
}

package "Core Layer" {
  [Lógica de Negócio]
  [Entities]
}

package "Foundation Layer" {
  [Utilities]
  [Connectors]
}

[Ecrãs de UI] --> [Lógica de Negócio]
[Lógica de Negócio] --> [Entities]
[Lógica de Negócio] --> [Utilities]
[Utilities] --> [Connectors]
@enduml
```

## Output

Os diagramas gerados devem ser guardados em `docs/outputs/` com extensão `.puml`.
Usar nomes descritivos em kebab-case: `docs/outputs/nome-do-diagrama.puml`.

## Procedimento

1. Identificar o tipo de diagrama mais adequado ao pedido
2. Consultar os exemplos de referência acima para a sintaxe correta
3. Construir o diagrama com dados reais do contexto (consultar `AGENTS.md` e código fonte se necessário)
4. Aplicar convenções de estilo para clareza visual
5. Validar que a sintaxe está correta e o diagrama é legível
6. Guardar o ficheiro `.puml` em `docs/outputs/`
7. Se necessário, consultar https://plantuml.com para sintaxe avançada

## Boas Práticas

- Manter os diagramas simples e focados — um diagrama por conceito
- Usar títulos descritivos com `title`
- Adicionar legendas com `legend` quando houver muitos elementos
- Limitar a profundidade de nesting para manter legibilidade
- Usar `autonumber` em diagramas de sequência quando a ordem importa
- Preferir diagramas verticais (top-down) para fluxos e horizontais (left-right) para arquitetura

## Armadilhas de Sintaxe — Diagramas de Atividades

Regras aprendidas em testes reais com visualizadores PlantUML. **Seguir rigorosamente** para evitar erros de parsing.

### Creole Markup em nós de atividade (`:...;`)

Dentro de nós de atividade, o PlantUML interpreta caracteres especiais como markup creole:
- `{texto}` → interpretado como **negrito** ou estilo
- `[texto]` → interpretado como markup
- `__texto__` → interpretado como sublinhado

**Regra:** NUNCA colocar `{Entity}.[Column]` ou SQL dentro do corpo de um nó de atividade. Colocar sempre num bloco `note right` adjacente, usando `~` como prefixo de escape: `~{Entity}.~[Column]`.

### Cor de nós de atividade — sintaxe correcta

A sintaxe antiga `#Cor:texto;` está **deprecada** e gera avisos visíveis no topo do diagrama.

**Sintaxe correcta (nova):** colocar a cor como stereotype **após** o terminador `;`:

```plantuml
' ❌ Deprecated — gera aviso
#LightBlue:Texto do nó;

' ✅ Correcto
:Texto do nó; <<#LightBlue>>

' ✅ Correcto (multi-linha)
:Linha 1
Linha 2; <<#E8F5E9>>
```

> **Nota sobre `if`:** nós de decisão (`if`) não suportam cor inline. A cor global dos diamantes é controlada via `skinparam activity { DiamondBackgroundColor }`. Para distinguir nós `if` adicionados vs existentes, usar o label de texto (ex: `[NOVO]`).

### Terminador `|` vs `;`

O caractere `|` é interpretado como **delimitador de swimlane**, não como terminador de nó.

**Regra:** Usar SEMPRE `;` como terminador de nós de atividade. Nunca `|`.

### Posicionamento de `note right` / `note left`

| Contexto | Suportado? | Solução |
|----------|-----------|---------|
| Após `:ação;` (atividade) | ✅ Sim | Uso normal |
| Após `start` | ✅ Sim | Uso normal |
| Após `if (...) then (...)` | ✅ Sim | Nota aparece no diamante de decisão |
| **Primeiro elemento dentro de `then`/`else`** | ❌ **Não** | **A nota deve vir DEPOIS do primeiro `:ação;` do branch. Colocar a nota antes de qualquer nó dentro do branch causa erro de parsing.** |
| Após `else (...)` | ❌ Não | Colocar nota no primeiro nó dentro do else |
| Após `switch (...)` | ❌ Não | Incluir info no label do switch: `switch (Info\nDetalhe)` |
| Após `case (...)` | ❌ Não | Colocar nota no primeiro nó dentro do case |
| Após `repeat` | ❌ Não | Colocar nota no primeiro nó dentro do loop |

**Exemplo correcto** — nota de condição dentro de um branch:
```plantuml
' ❌ ERRO: note antes de qualquer nó dentro do branch
if (Válido?) then (Não)
  note right
    Condição: ...
  end note
  :Assign ErrorMessage; <<#FFCDD2>>
  end

' ✅ CORRECTO: note após o primeiro nó
if (Válido?) then (Não)
  :Assign ErrorMessage; <<#FFCDD2>>
  note right
    **Condição verificada:**
    Entity.Id = NullIdentifier()
  end note
  end
```

### Escape `~` em notas

Dentro de blocos `note`, usar `~` antes de caracteres que possam ser interpretados como markup:
- `~{` → literal `{`
- `~[` → literal `[`
- `~*` → literal `*`

Exemplo:
```plantuml
note right
  SELECT ~{Candidate}.~[Name]
  FROM ~{Candidate}
end note
```

### `note bottom` não existe em diagramas de atividade

**IMPORTANTE:** `note bottom` é exclusivo de **sequence diagrams**. Em **activity diagrams** não existe — usar `note right` ou `note left`.

Adicionalmente, notas devem ser colocadas **antes** do bloco `legend right ... endlegend`. Uma nota após `endlegend` causa erro de parsing.

```plantuml
' ❌ ERRO: note bottom não existe em activity diagrams
stop
legend right
  |= Col |= Val |
endlegend
note bottom
  Texto
end note

' ✅ CORRECTO: note right, antes do legend
stop
note right
  Texto do contrato ou contexto
end note
legend right
  |= Col |= Val |
endlegend
```

### Swimlanes — cuidado com `|`

Se o diagrama usa swimlanes (`|#cor| Nome |`), qualquer `|` solto no ficheiro pode ser interpretado como troca de lane. Evitar `|` em qualquer outro contexto.

### Swimlanes são incompatíveis com `legend right` e `note bottom`

**IMPORTANTE:** Declarar uma swimlane (`|NomeDaLane|`) num diagrama de atividade que também utiliza `legend right ... endlegend` ou `note bottom ... end note` causa **Syntax Error? (Assumed diagram type: activity)**.

**Regra:** Não usar swimlanes em diagramas que precisem de `legend` ou `note bottom`. Se for necessário distinguir elementos visualmente, usar cores de nós via `<<#cor>>` ou notas laterais em vez de swimlanes.

```plantuml
' ❌ ERRO: swimlane + legend/note bottom
|FluxoPrincipal|
start
:Ação;
stop
legend right
  |= Col1 |= Col2 |
endlegend

' ✅ CORRECTO: sem swimlane
start
:Ação;
stop
legend right
  |= Col1 |= Col2 |
endlegend
```
