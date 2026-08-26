# Charter 001 — Robustez de login e sessão

**Duração sugerida:** 60 minutos  
**Missão:** Explorar como o CoffeeHub cria, mantém e encerra sessões de usuários.

## Riscos e heurísticas

- Tentativas repetidas e bloqueio de conta.
- Login em múltiplas abas ou dispositivos.
- Expiração de sessão durante uma ação.
- Retorno do navegador após logout e troca de senha.

## Abordagem

Alternar credenciais válidas e inválidas, abrir duas sessões e interromper o fluxo em momentos diferentes. Usar a heurística **SFDIPOT** para observar estrutura, função, dados, interfaces, plataforma, operações e tempo.

## Oráculos

Política de segurança, mensagens compreensíveis ao usuário e comportamento esperado de autenticação.

## Saídas esperadas

Mapa de comportamentos de sessão, perguntas para produto e relatos de defeito quando houver resultado repetível.
