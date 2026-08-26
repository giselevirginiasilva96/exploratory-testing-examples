# Charter 002 — Integridade do checkout

**Duração sugerida:** 60 minutos  
**Missão:** Investigar se valores, itens e estado do carrinho permanecem corretos durante o checkout.

## Áreas de exploração

- Alterar quantidade, remover item e aplicar cupom.
- Atualizar ou voltar páginas durante o checkout.
- Abrir o mesmo carrinho em duas abas.
- Alternar conectividade antes da confirmação.

## Perguntas guia

- Total, desconto, frete e itens permanecem consistentes?
- O usuário entende se o pedido foi criado?
- Uma falha transitória permite retomar o fluxo sem duplicar pedido?

## Critério de encerramento

Cobrir ao menos um caminho feliz, uma interrupção e uma variação de preço/promoção, documentando riscos restantes.
