
# Allô Kapri · Backend (Render-ready)

Estrutura:
- `server/index.js` → entrypoint do Express
- `package.json` (raiz) → dependências + script `start`

## Rodar localmente
```bash
npm install
npm start
```

## Deploy no Render (Web Service)
- Root Directory: (esta pasta do backend)
- Build Command: `npm install`
- Start Command: `node server/index.js`
- Environment: Node
- Variáveis (.env no Render): `PORT`, `EXCEL_PATH` (se usar), etc.
