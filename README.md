# Varal — Work-in-Progress & Unfinished Project Archive

> An archive and social concept for hanging unfinished software, hardware experiments, frozen prototypes, and open questions in plain sight.

![Varal Standalone Archive Preview](assets/varal-preview.png)

---

## Two Ways to Run

### 1. Standalone Local-First Demo (`index.html` / `varal-demo.html`)
Zero-dependency, offline-first browser archive that runs directly from any static server:
- Filter entries by status (`All`, `Active`, `Frozen`, `Missing`) and search by title, stack, or open note.
- Pin new WIP entries directly in the browser (`localStorage`), jump to a random entry, and switch between `PT | EN`.

```powershell
python -m http.server 8080
# Open http://127.0.0.1:8080/
```

### 2. Full Next.js + Supabase App (`app/`, `lib/supabase/`)
The repository also includes the early Next.js + TypeScript + Supabase concept supporting authentication, posts, collections, and direct messages.

**Requirements:** Node.js 20+ and a configured Supabase project.

```powershell
npm install
npm run dev
```

---

## Repository Structure

```text
Varal/
├── index.html / varal-demo.html   # Standalone local-first archive UI
├── app/                           # Next.js App Router pages (feed, studio, entities, graveyard)
├── components/                    # UI primitives and layout components
├── lib/supabase/                  # Supabase client, auth, posts, and messages helpers
├── canon/ & curation/             # Archive canon manifests and validation scripts
└── assets/varal-preview.png       # UI preview
```

---

## Project History

- **Public release:** repository created 2026-09-11.
- **Lineage:** Original development dates are not verified; the repository creation date is the only verified date.
- **Last verified push:** 2026-12-16. Status: early concept.
- **Development and AI assistance:** Most code was generated with AI coding assistants (including Codex, ChatGPT and Claude) under the owner's direction; some parts were written by the owner. Line-by-line authorship is not claimed. Owner's contribution: requirements, technical direction, domain knowledge, testing, quality evaluation, integration and decisions.

## Em Português

**Varal** é um arquivo e conceito de rede social voltado para projetos inacabados, protótipos congelados e experimentos em andamento.

- **Modo Standalone (`index.html` / `varal-demo.html`):** funciona 100% offline no navegador com filtros (`Active`, `Frozen`, `Missing`), busca, criação local de cards (`localStorage`) e alternância `PT | EN`.
- **Modo Completo (`Next.js + Supabase`):** estrutura inicial com autenticação, feed, coleções e mensagens diretas (requer Node.js 20+ e projeto Supabase configurado).
