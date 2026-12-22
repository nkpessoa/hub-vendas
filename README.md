# Hub Vendas · app (PWA)

App instalável do Hub Vendas do Grupo Revalle. É só a "casca": abre o link do Hub (Apps Script) em tela cheia, com ícone e nome próprios.
Não guarda dados nem senhas. Login, PIN e dados continuam no Hub.

- `index.html` · abre o Hub em tela cheia, com tela de abertura e aviso de sem internet.
- `manifest.webmanifest` · nome, cores e ícones do app.
- `sw.js` · guarda só esta casca para abrir rápido; o Hub vem sempre da internet.
- `icons/` · ícones com a marca Revalle.

Requisito no Apps Script: `doGet` com `setXFrameOptionsMode(ALLOWALL)` (Hub v1.6+).

## Instalar no celular
- **Android (Chrome):** abrir o endereço do app › menu ⋮ › **Instalar app** (ou "Adicionar à tela inicial").
- **iPhone (Safari):** abrir o endereço › Compartilhar › **Adicionar à Tela de Início**.
