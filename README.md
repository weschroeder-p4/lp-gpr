# GPR Financeiro — Página de Vendas

Landing page estática do GPR Financeiro, pronta para publicação no **Cloudflare Pages** com o domínio **p4gestao.com.br**.

## Estrutura

```
.
├── index.html                    # Arquivo servido na raiz do domínio
├── gpr-financeiro-landing.html   # Cópia original (backup)
├── images/                       # WebP (primário) + PNG (fallback)
│   ├── hero-mockup.{webp,png}
│   ├── mockup-dashboard.{webp,png}
│   └── curso-bonus.{webp,png}
├── _headers                      # Headers de cache e segurança do Cloudflare Pages
├── .gitignore
└── README.md
```

Site 100% estático (HTML + CSS inline, sem JS). Sem build, sem dependências.

**Peso das imagens:** ~250 KB no total (WebP servido a 95% dos navegadores). Fallback PNG (~2,6 MB) só para navegadores antigos.

---

## Passo 1 — Subir para o GitHub

No terminal, dentro desta pasta:

```bash
git init
git add .
git commit -m "Initial commit: GPR Financeiro landing"
git branch -M main
```

Crie o repositório no GitHub (https://github.com/new). Nome sugerido: `gpr-financeiro-landing`. Deixe **vazio** (sem README, sem .gitignore). Depois:

```bash
git remote add origin https://github.com/SEU_USUARIO/gpr-financeiro-landing.git
git push -u origin main
```

---

## Passo 2 — Conectar ao Cloudflare Pages

1. Acesse https://dash.cloudflare.com → **Workers & Pages** → **Create** → aba **Pages** → **Connect to Git**.
2. Autorize o GitHub e selecione o repositório `gpr-financeiro-landing`.
3. Configure o build:
   - **Project name:** `gpr-financeiro` (ou o que preferir — vira o subdomínio `.pages.dev`)
   - **Production branch:** `main`
   - **Framework preset:** `None`
   - **Build command:** (deixe em branco)
   - **Build output directory:** `/` (raiz)
4. Clique em **Save and Deploy**. Em ~1 minuto o site fica no ar em `https://gpr-financeiro.pages.dev`.

A cada `git push` para `main`, o Cloudflare faz deploy automático.

---

## Passo 3 — Configurar o domínio p4gestao.com.br

**Pré-requisito:** o domínio `p4gestao.com.br` precisa estar adicionado à sua conta Cloudflare (aba **Websites** no dashboard). Se ainda não estiver, adicione-o e atualize os nameservers no registrador (Registro.br, GoDaddy, etc.).

Depois:

1. No projeto do Pages → aba **Custom domains** → **Set up a custom domain**.
2. Digite `p4gestao.com.br` → **Continue** → **Activate domain**. O Cloudflare cria o CNAME automaticamente porque o domínio já está na conta.
3. Repita para `www.p4gestao.com.br` (recomendado) para que o `www` também funcione.
4. Em **Websites → p4gestao.com.br → Rules → Redirect Rules**, crie um redirect `www.p4gestao.com.br` → `p4gestao.com.br` (ou o contrário, dependendo de qual você quer como canônico).

SSL sai automático em minutos. Pronto — https://p4gestao.com.br servindo o `index.html`.

---

## Atualizações futuras

Edite o `index.html`, commit e push:

```bash
git add index.html
git commit -m "Ajuste no hero"
git push
```

Cloudflare Pages reimplanta sozinho.

---

## Notas técnicas

- O HTML usa fontes do Google Fonts e ícones do Tabler via CDN (jsdelivr) — nada precisa ser hospedado localmente.
- Se quiser adicionar analytics (Cloudflare Web Analytics, Plausible, GA), o snippet vai no `<head>` do `index.html`.
- Para adicionar formulário de captura de leads sem backend, considere Cloudflare Pages Functions ou um serviço tipo Formspree/Netlify Forms.
