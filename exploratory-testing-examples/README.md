# Exploratory Testing Examples

Exemplos fictícios de testes exploratórios para o **CoffeeHub**, uma plataforma de pedidos de café. O foco é tornar visível o raciocínio por trás da exploração: objetivo, riscos, abordagem e descobertas.

## Charters

| Charter | Foco | Riscos principais |
| --- | --- | --- |
| [001](charters/charter-001-login.md) | Login e sessão | força bruta, expiração, abas simultâneas |
| [002](charters/charter-002-checkout.md) | Checkout | preço, duplicidade, recuperação de fluxo |
| [003](charters/charter-003-pagamentos.md) | Pagamentos | falha parcial, idempotência, confirmação |
| [004](charters/charter-004-mobile.md) | App mobile | conectividade, permissões, interrupções |

## Estrutura de uma sessão

Cada charter indica uma missão limitada no tempo, uma heurística de exploração e oráculos de teste. As notas de sessão registram o que foi coberto, observações e próximos passos — não são roteiro rígido nem documentação de sistema real.

## Como usar

1. Escolha um charter e reserve uma sessão de 45–60 minutos.
2. Execute a missão, registrando dados de teste fictícios e evidências sem informações sensíveis.
3. Classifique observações como questão, risco, ideia de teste ou possível defeito.
4. Converta defeitos confirmados em relatórios reproduzíveis.

> Projeto de portfólio. Produto, dados e resultados são fictícios.
