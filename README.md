# Almoxarifado Inteligente – Richard Lemos

Aplicação responsiva de controle de estoque com cadastro de produtos, QR Code permanente por produto, leitura por câmera, entradas, retiradas, histórico, etiquetas em lote, exportação CSV e backup JSON.

- Instalação no Bitnami/Apache: consulte `INSTALACAO_BITNAMI.md`.
- Sincronização entre dispositivos: consulte `CONFIGURACAO_SUPABASE.md`.
- Para começar sem banco online, deixe `config.js` vazio e use em `http://localhost/almoxarifado/`.

**Atenção:** o modo local salva os dados somente no navegador atual. Sincronização entre dispositivos só funciona após configurar o Supabase e entrar com a mesma conta em cada aparelho.
