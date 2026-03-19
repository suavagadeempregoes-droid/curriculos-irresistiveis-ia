# Currículos Irresistíveis com IA — Landing Page

Site de vendas completo. Substitua `https://SEULINKAQUI.com` pelo link real do seu produto antes de publicar.

---

## 🚀 Deploy no Vercel (recomendado — gratuito)

### Opção A — Vercel via GitHub (automático)
1. Faça upload deste projeto para um repositório no GitHub
2. Acesse [vercel.com](https://vercel.com) → **Add New Project**
3. Importe o repositório
4. Clique em **Deploy** — pronto, link ao vivo em segundos

### Opção B — Vercel CLI (sem GitHub)
```bash
npm i -g vercel
vercel --prod
```
O terminal pedirá login e gerará um link público instantaneamente.

---

## 🐙 Deploy no GitHub Pages (gratuito)

1. Faça upload dos arquivos para um repositório público no GitHub
2. Vá em **Settings → Pages**
3. Em *Source*, escolha **GitHub Actions**
4. O workflow `.github/workflows/deploy.yml` já está configurado
5. Faça qualquer commit na branch `main` → deploy automático

Seu site estará em: `https://SEU-USUARIO.github.io/NOME-DO-REPO`

---

## ✏️ Personalização obrigatória

| O que mudar | Onde |
|---|---|
| Link de compra | Todos os `https://SEULINKAQUI.com` no `index.html` |
| Nome do produto | Seção `<title>` e `.nav__logo` |
| Depoimentos | Seção `<!-- TESTIMONIALS -->` |
| Preço | `.price-card__new`, `.total-value__now`, sticky bar |

---

## 📁 Estrutura de arquivos

```
├── index.html          ← site completo (tudo em um arquivo)
├── vercel.json         ← configuração Vercel
├── .github/
│   └── workflows/
│       └── deploy.yml  ← GitHub Actions para GitHub Pages
└── README.md
```

Feito com HTML puro — zero dependências, carrega instantaneamente.
