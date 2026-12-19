# Instalar no Bitnami (Windows)

Este pacote é uma aplicação web estática (HTML, CSS e JavaScript). Não precisa instalar PHP nem criar banco MySQL para o modo local. O Bitnami/Apache apenas publica os arquivos.

## 1. Copiar os arquivos
1. Extraia o ZIP.
2. Localize a pasta `almoxarifado` que contém `index.html`.
3. Copie a pasta inteira para a pasta `htdocs` da sua instalação Bitnami. Exemplos comuns:
   - `C:\Bitnami\wampstack-...\apache2\htdocs\almoxarifado\`
   - `C:\Bitnami\wampstack-...\apache2\htdocs\almoxarifado\`
4. Inicie o serviço Apache pelo painel do Bitnami.
5. No computador, abra `http://localhost/almoxarifado/`.

> O caminho exato do `htdocs` varia conforme a versão e o local em que o Bitnami foi instalado.

## 2. Usar no modo local
- Abra o endereço acima e cadastre os produtos.
- Os dados ficam no armazenamento do navegador desse computador. Não são compartilhados automaticamente com outro navegador ou celular.
- Faça backups JSON regularmente.
- Para a câmera, permita o acesso quando o navegador solicitar. `localhost` é considerado contexto seguro pelos navegadores modernos.

## 3. Instalar como aplicativo
- Com a página aberta no Chrome ou Edge, use o ícone de instalação na barra de endereço, quando disponível, ou o botão **Instalar aplicativo** dentro da página.
- Para instalar em um celular na rede local, o endereço precisa ser servido por HTTPS válido. Não use o IP HTTP do computador para tentar liberar a câmera; os navegadores normalmente bloqueiam câmera fora de HTTPS/localhost.

## 4. Sincronizar computador e celular (opcional)
O modo online exige um projeto Supabase:
1. Crie um projeto em https://supabase.com/.
2. No SQL Editor, execute o arquivo `supabase.sql` em um projeto novo.
3. Em Project Settings > API, copie a Project URL e a chave pública `anon`/`publishable`.
4. Preencha os campos `SUPABASE_URL` e `SUPABASE_ANON_KEY` no arquivo `config.js`.
5. Publique a pasta em um endereço HTTPS e entre com a mesma conta em todos os aparelhos.
6. Cadastre uma conta no próprio formulário do aplicativo. Se a confirmação de e-mail estiver ativa, confirme o e-mail antes de entrar.

**Importante:** o SQL foi preparado para um projeto Supabase novo. Não o execute por cima do banco antigo da demonstração sem antes revisar/migrar os dados. Nunca coloque a chave `service_role` no `config.js` ou no navegador.

## Limitações e cuidados
- Sem Supabase configurado, o aplicativo funciona apenas localmente no navegador atual.
- A sincronização online exige Supabase configurado, conta autenticada e o mesmo usuário nos dispositivos.
- As bibliotecas de QR Code são carregadas por CDN; gerar e ler QR Code requer internet para carregar essas bibliotecas. O núcleo da interface fica em cache após a primeira abertura, mas o modo offline completo não está garantido.
- O arquivo `config.js` inicialmente vem vazio de propósito.
- Faça cópias de segurança. O modo local e o banco Supabase são armazenamentos diferentes; não migram dados automaticamente entre si.
