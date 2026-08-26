# Notas de sessão — Login e sessão (exemplo)

**Charter:** 001  
**Tempo:** 55 minutos  
**Dados:** contas fictícias de teste

## Coberto

- Login válido e inválido.
- Duas abas autenticadas com o mesmo usuário.
- Logout e retorno pelo botão Voltar.
- Alteração de senha em uma das abas.

## Observações

- Mensagem de credenciais inválidas não revela se o e-mail existe.
- Após mudança de senha, uma sessão paralela manteve acesso a pedidos: possível defeito, requer reprodução controlada.
- Não foi possível validar o limite de tentativas porque o ambiente de demonstração não expõe essa política.

## Próximos passos

Confirmar invalidação de sessão em outro navegador e verificar o comportamento após expiração por inatividade.
