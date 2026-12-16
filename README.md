# Momento Beleza — Site institucional

Site de apresentação do **Momento Beleza**, o app de agendamento e gestão para profissionais de beleza.

Página única, estática (HTML/CSS/JS), sem build. Hospedada no **Cloudflare Pages**.

## Arquivos
- `index.html` — a página completa
- `icon.png` — ícone da marca (nav, hero, favicon grande)
- `favicon.png` — favicon

## Deploy (Cloudflare Pages)
1. Cloudflare → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**
2. Selecione este repositório
3. Build settings:
   - **Framework preset:** None
   - **Build command:** *(vazio)*
   - **Build output directory:** `/` (raiz)
4. Deploy. Depois, em **Custom domains**, adicione `momentobeleza.com.br` / `www`.

Qualquer `git push` na branch principal republica o site automaticamente.

---
Desenvolvido pela **Conectta – Soluções em TI** · www.conectta.com.br
