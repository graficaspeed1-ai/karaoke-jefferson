# Karaokê da Família 🎤

Karaokê de festa feito para o Jefferson, nos dois formatos: TV pelo navegador e APK no celular.

## Como usar na festa

1. **Na TV ou no computador:** abra o site, toque em **Criar sala na TV**. Aparecem um QR code e um código de 4 letras/números. Ligue o microfone na caixa de som.
2. **No celular de cada um:** aponte a câmera para o QR code da TV (ou abra o site e digite o código). Escreva o nome.
3. **Escolher música:** toque em "Abrir no YouTube", procure a música com a palavra karaokê, copie o link do vídeo, cole no app e toque em **Entrar na fila**.
4. **Na TV:** toque em **Próxima da fila** para começar. Quem está cantando aparece na tela com a fila e o ranking.
5. **Nota:** durante a apresentação, a família manda emoji pelo celular. Cada emoji vira 1 ponto. Ao terminar (botão **Terminei de cantar** ou **Próxima**), os pontos entram no ranking da noite.

## Como funciona por dentro

- Sem cadastro e sem servidor próprio: a TV é a anfitriã da sala e os celulares conectam direto nela (WebRTC via PeerJS). Fechou a TV, a sala acabou. O nome digitado só aparece na fila.
- As músicas são vídeos de karaokê do YouTube incorporados na página. Nada é baixado nem hospedado.
- O APK é o mesmo app numa janela Android, apontando para o site publicado.

## Arquivos

- `index.html`, `peerjs.min.js`, `qrcode.min.js`, `_headers` — o site (Cloudflare Pages, projeto `karaoke-jefferson`).
- `app/`, `build.gradle`, `settings.gradle`, `.github/workflows/build-apk.yml` — o APK, compilado pelo GitHub Actions (artifact `karaoke-familia-apk`).
