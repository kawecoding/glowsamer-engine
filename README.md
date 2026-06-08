# Glowsamer Engine — Deploy

## Opção 1: Vercel (mais fácil, domínio temporário grátis)

1. Vá em https://vercel.com e crie uma conta (pode usar Google/GitHub)
2. Clique em **"Add New" → "Project"**
3. Escolha **"Import Git Repository"** OU clique em **"Upload"** (arraste o ZIP ou a pasta)
4. Framework: selecione **Vite**
5. Clique **Deploy**
6. Em ~1 min seu site estará no ar com o link: `seu-projeto.vercel.app`

## Opção 2: Netlify (também grátis, com domínio temporário)

1. Vá em https://app.netlify.com
2. Arraste a **pasta `dist`** (após build) para a tela — OU conecte ao GitHub
3. Para build manual local:
   ```
   npm install
   npm run build
   ```
   Depois arraste a pasta `dist/` gerada para o Netlify
4. Link gerado: `random-name.netlify.app`

## Opção 3: GitHub Pages / Cloudflare Pages

- Suba os arquivos num repositório GitHub
- Em Vercel/Netlify/Cloudflare Pages, conecte o repo — build automático

## Domínio personalizado

- Compre um domínio (ex: Namecheap, GoDaddy, Registro.br ~R$40/ano)
- No painel da Vercel/Netlify → Settings → Domains → adicione seu domínio
- Configure o DNS apontando para a plataforma

## Estrutura do projeto
```
├── index.html        ← entrada
├── package.json      ← dependências
├── vite.config.js    ← config Vite
└── src/
    ├── main.jsx      ← bootstrap React
    └── App.jsx       ← Glowsamer Engine (todo o app)
```
Commit
