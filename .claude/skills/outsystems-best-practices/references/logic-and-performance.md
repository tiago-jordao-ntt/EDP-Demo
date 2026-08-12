# Lógica e Performance — Boas Práticas OutSystems

## Referência Oficial
- https://github.com/OutSystems/docs-product/tree/master/src/building-apps/logic
- https://success.outsystems.com/documentation/best_practices/performance/

## Server Actions

### Boas Práticas
- Manter Server Actions pequenas e focadas numa única responsabilidade
- Usar **Exception Handling** em todas as Actions que acedem a dados ou serviços externos
- Retornar **Output Parameters** claros e tipados
- Não usar variáveis de Session para passar dados entre Actions — usar parâmetros
- Validar inputs no início da Action (fail-fast)
- Usar **Transactions** implícitas do OutSystems (cada Server Action é uma transação)

### Naming
- CRUD: `EntityCreate`, `EntityUpdate`, `EntityDelete`, `EntityGetById`
- Lógica de negócio: `EntityAction` (ex: `OrderClose`, `CustomerApprove`)
- Validações: `EntityValidate` (ex: `OrderValidateCreation`)

## Client Actions

### Boas Práticas
- Minimizar chamadas a Server Actions — agrupar operações no servidor
- Usar **Client Variables** apenas para dados de sessão pequenos
- Implementar feedback visual (loading, mensagens) em operações assíncronas
- Tratar erros de rede e timeout nas chamadas ao servidor

## Screen Actions

### Performance
- Minimizar lógica na **Preparation** — carregar apenas o essencial
- Usar **Data Actions** com `Fetch on demand` para dados não críticos
- Evitar lógica pesada em `OnRender` ou `OnReady`
- Usar **If widgets** para rendering condicional em vez de lógica JavaScript

## Tratamento de Erros

### Padrão Recomendado
1. **User Exceptions** — Para erros de validação de negócio (mensagem para o utilizador)
2. **Database Exceptions** — Para erros de acesso a dados (logging + mensagem genérica)
3. **All Exceptions** — Último recurso, para erros inesperados (logging + redirect)

### Regras
- Nunca ignorar exceções silenciosamente
- Registar logs com contexto suficiente para diagnóstico
- Não expor detalhes técnicos ao utilizador final

## Security

### Boas Práticas
- Validar **Roles** em todos os ecrãs e Server Actions expostas
- Usar inputs tipados — nunca confiar em dados do client-side
- Sanitizar inputs de texto para prevenir XSS
- Não guardar dados sensíveis em Client Variables
- Aplicar **CSRF tokens** (automático no OutSystems, não desativar)

## Performance Geral

### Checklist
- [ ] Aggregates com Max Records definidos
- [ ] Sem Aggregates dentro de ciclos
- [ ] Índices nas colunas de filtro
- [ ] Server Actions sem lógica desnecessária
- [ ] Preparação do ecrã minimizada
- [ ] Cache ativado para dados estáticos
- [ ] Imagens otimizadas
- [ ] JavaScript externo minimizado
