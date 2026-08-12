# Data Model e Entities — Boas Práticas OutSystems

## Referência Oficial
- https://github.com/OutSystems/docs-product/tree/master/src/building-apps/data
- https://success.outsystems.com/documentation/best_practices/development/outsystems_platform_best_practices/

## Regras de Data Model

### Entities
- Cada Entity deve ter um propósito claro e singular
- Usar **Id** auto-gerado (Long Integer) como chave primária
- Adicionar atributo `IsActive` (Boolean) para soft-delete em vez de eliminar registos
- Incluir sempre atributos de auditoria: `CreatedDate`, `UpdatedDate`, `CreatedBy`, `UpdatedBy`
- Usar **Static Entities** para listas de valores fixos (ex: Status, Types)

### Relacionamentos
- Usar **Foreign Keys** com `Delete Rule` apropriada (Protect vs Ignore)
- Evitar relações Many-to-Many diretas — criar Entity intermédia
- Nomear Foreign Keys com o padrão: `EntityNameId` (ex: `CustomerId`, `OrderId`)

### Índices
- Criar índices para colunas usadas frequentemente em filtros e joins
- Indexar Foreign Keys que participam em Aggregates pesados
- Evitar índices excessivos que degradam a performance de escrita

## Aggregates e Queries

### Boas Práticas
- Preferir **Aggregates** a **SQL Queries** (são otimizados pelo platform)
- Usar **Max Records** sempre que não se precisa de todos os registos
- Aplicar filtros no Aggregate em vez de filtrar depois em lógica
- Usar **Calculated Attributes** no Aggregate em vez de lógica posterior
- Para queries complexas inevitáveis, usar **SQL** com parâmetros (nunca concatenar valores)

### Performance
- Evitar Aggregates dentro de ciclos (N+1 query problem)
- Usar **Join** no Aggregate em vez de múltiplos Aggregates separados
- Considerar **cache** para dados estáticos ou que mudam raramente
