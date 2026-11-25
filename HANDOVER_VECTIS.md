# 🤝 Handover — Página Empresarial do VECTIS (`thpsystems.com.br`)

> Documento de continuidade para o próximo chat no workspace atualizado.

---

## 📁 Novos Caminhos do Workspace (Atualizados)

- **Site institucional:** `/home/hiago/Workspace/THP/thpsystems.com.br` *(antigo `thpsystems.github.io`)*
- **Plataforma VECTIS (Demo):** `/home/hiago/Workspace/THP/vectis` *(antigo `nexus_obra`)*

---

## ⚠️ Regras de Ambiente & Portas

- **Portas ocupadas na máquina:** `8080` e `8085` estão reservadas por outros serviços — **não utilizar**.
- **Portas de preview recomendadas:**
  - Site institucional (`thpsystems.com.br`): `8086`
  - Demo VECTIS (`vectis`): `8087`
- **Browser de desenvolvimento:** sempre abrir URLs locais no Chromium (`chromium <url> &`).

---

## ✅ O Que Já Foi Feito

1. **Página do VECTIS criada:** `projetos/vectis/index.html`
   - Segue `guia_de_identidade.md` (CSS customizado, Design Tokens, Dark/Light Mode, `.mesh-bg`, `.app-container`, sem Tailwind, sem `text-align: justify`).
   - Marca SVG geométrica do VECTIS, 6 módulos multi-persona (*Build*, *Supply*, *Crew*, *Tech*, *Realty*, *Home*).
   - **Pilares Tecnológicos & Confiança** com copy comercial (incluindo *VECTIS Escrow*, *Selos VECTIS* próprios, *Visibilidade em Tempo Real = Obra Previsível*, *Economia* e *Blindagem* — **sem** menções/vínculos a CREA/CAU/CRECI).
   - **Vantagens de Ficar no Ecossistema (Beta):** *Clube de Vantagens*, *Meritocracia*, *Premiações* e *Fidelidade*.
   - **Modelo de Negócio & Fontes de Receita:** *SaaS B2B*, *Marketplace Take-Rate*, *Fintech / Escrow & Mesa CCA* e *Selos VECTIS & White-Label*.
   - **Popup Modal (`<dialog>`) da Demo Interativa:** abre `http://localhost:8087/` em ambiente local (`localhost`/`127.0.0.1`) e `https://thpsystems.com.br/VECTIS/` em produção.
2. **Rota curta:** `vectis/index.html` redirecionando para `/projetos/vectis/`.
3. **Home (`index.html`):** VECTIS adicionado como 3ª Plataforma Flagship e no `JSON-LD` (`hasOfferCatalog`).
4. **THP Labs (`labs/index.html`):** card do VECTIS adicionado em *Projetos & P&D Ativos* (TRL 6).
5. **Sitemap (`sitemap.xml`):** URL `https://thpsystems.com.br/projetos/vectis/` registrada.

---

## 🚀 Próximos Passos no Próximo Chat

1. Subir os servidores locais nas portas `8086` (`thpsystems.com.br`) e `8087` (`vectis`) e validar visualmente no Chromium (`http://localhost:8086/projetos/vectis/`), incluindo o popup da demo e o Light/Dark Mode.
2. Revisar eventuais ajustes finais de copy ou layout e realizar `git commit` / `git push`.

