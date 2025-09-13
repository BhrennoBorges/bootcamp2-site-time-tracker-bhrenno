# Bootcamp Helper — Site Time Tracker (Manifest V3)

Extensão para Chrome que **cronometra o tempo por domínio**. Mostra um **painel flutuante** na página e um **resumo no popup**.

## Recursos
- Contagem de tempo somente quando a aba está **visível**.
- Persistência em `chrome.storage.local` (sem servidores).
- **Popup** com tempo do domínio atual e botões para **zerar**.
- **Preferência** para exibir ou ocultar o painel flutuante.
- MV3 puro: background **service worker**, content script e host permissions.

## Instalação local
1. `chrome://extensions` → ative **Developer mode**.
2. **Load unpacked** → selecione a pasta do projeto.
3. Abra qualquer site, aguarde alguns segundos, e veja o **painel flutuante** contando.
4. Clique no ícone da extensão para abrir o **popup**.

## Estrutura
```
src/
 ├─ content/           tracker.js, tracker.css
 ├─ background/        service-worker.js
 ├─ popup/             popup.html, popup.css, popup.js
 ├─ options/           options.html
 ├─ assets/            logo.svg
 └─ styles/            global.css
icons/                 icon16/32/48/128.png
docs/                  index.html, styles.css, img/
manifest.json
```

## Permissões
- `storage` — salvar tempos e preferências.
- `host_permissions`: `http://*/*` e `https://*/*` — para rodar o content script.

## Privacidade
- Não há coleta externa ou envio de dados.
- Todos os registros ficam no seu navegador.

## Licença
MIT
