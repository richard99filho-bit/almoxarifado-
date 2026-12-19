# Configuração Supabase (sincronização)

1. Crie um projeto Supabase novo.
2. Abra SQL Editor e execute `supabase.sql`.
3. Em Project Settings > API, copie Project URL e a chave pública `anon`/`publishable`.
4. Edite `config.js` e preencha:

```js
window.ALMOX_CONFIG = {
  SUPABASE_URL: "https://SEU-PROJETO.supabase.co",
  SUPABASE_ANON_KEY: "SUA_CHAVE_PUBLICA_ANON_OU_PUBLISHABLE"
};
```

5. Publique novamente a pasta em HTTPS.
6. Na tela de acesso, crie uma conta e confirme o e-mail se solicitado.
7. Entre com a mesma conta no computador e no celular para acessar o mesmo estoque.

O banco aplica RLS para restringir produtos e movimentações ao usuário autenticado. O registro de movimentações é feito pela função SQL protegida; o aplicativo não recebe permissão direta para alterar saldos nem inserir movimentações. Cada conta tem seu próprio estoque. Não compartilhe a chave `service_role`; ela nunca deve aparecer no navegador.

**Migração:** o SQL foi escrito para banco novo. Se você já executou o SQL da demonstração anterior, não rode este script por cima sem uma migração planejada. Faça backup primeiro.

Documentação oficial: https://supabase.com/docs/guides/database/postgres/row-level-security e https://supabase.com/docs/guides/auth.
