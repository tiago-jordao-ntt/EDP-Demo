# Arquitetura e Design OutSystems

## Referência Oficial
- https://github.com/OutSystems/docs-product/tree/master/src/building-apps/architecture
- https://success.outsystems.com/documentation/best_practices/architecture/

## Princípios de Arquitetura

### Camadas da Arquitetura (Architecture Canvas)
1. **End-User Layer** — Módulos de UI (screens, flows)
2. **Core Layer** — Lógica de negócio reutilizável (entities, business rules)
3. **Foundation Layer** — Componentes técnicos transversais (utilities, connectors)

### Regras Gerais
- Server Actions de negócio devem estar isoladas e reutilizáveis
- Evitar dependências circulares entre módulos
- Usar **Public** apenas em elementos que precisam ser expostos a outros módulos
- Respeitar a separação de camadas — não misturar lógica de UI com lógica de negócio

## Design Patterns

### Screen Design
- Usar **Aggregates** em vez de SQL queries sempre que possível
- Implementar **Preparation** apenas para dados essenciais ao carregamento do ecrã
- Usar **Data Actions** para carregamento assíncrono de dados secundários
- Manter a lógica de UI separada da lógica de negócio

### Reutilização
- Criar **Blocks** reutilizáveis para componentes de UI repetidos
- Mover lógica complexa para **Server Actions** dedicadas
- Usar **Structures** para transferência de dados complexos entre camadas

## Naming Conventions

| Elemento | Convenção | Exemplo |
|----------|-----------|---------|
| Entity | PascalCase, singular | `Customer`, `Order` |
| Entity Attribute | PascalCase | `FirstName`, `OrderDate` |
| Server Action | Entity + Verbo | `CustomerCreate`, `OrderGetById` |
| Screen | Funcionalidade + Tipo | `CustomerList`, `OrderDetail` |
| Block | Bloco + Funcionalidade | `OrderItemCard` |
| Client Action | On + Evento | `OnSaveClick`, `OnFilterChange` |
| Local Variable | PascalCase descritivo | `IsEditing`, `SelectedCustomerId` |
