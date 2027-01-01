# Meu Financeiro

Aplicativo web instalável (PWA), com armazenamento local neste navegador.

## Arquivos
- `index.html`: aplicativo.
- `manifest.json`: nome, ícone e configuração de instalação.
- `sw.js`: cache do aplicativo para abrir offline depois do primeiro acesso online.
- `icons/`: ícones do aplicativo.

## Publicar no GitHub Pages
1. Crie um repositório público chamado `meu-financeiro`.
2. Envie todos os arquivos e a pasta `icons` para a raiz do repositório.
3. Em **Settings → Pages**, selecione **Deploy from a branch**, branch `main` e pasta `/ (root)`.
4. Aguarde a publicação. O endereço será `https://SEU-USUARIO.github.io/meu-financeiro/`.

## Instalar no iPhone
1. Abra o endereço publicado no Safari.
2. Toque em **Compartilhar**.
3. Escolha **Adicionar à Tela de Início**.
4. Confirme o nome **Meu Financeiro** e toque em **Adicionar**.

## Instalar no Android
Abra o endereço no Chrome e use **Instalar app** ou **Adicionar à tela inicial** no menu do navegador.

## Importante
Os lançamentos ficam no armazenamento local do navegador e não sincronizam entre dispositivos nesta versão. O modo offline funciona depois que o site é carregado uma primeira vez com internet. O botão **Exportar para ChatGPT** copia o resumo para você colar na conversa.
