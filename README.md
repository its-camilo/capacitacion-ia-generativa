[Español](README.es.md)

# Generative AI Training

Website for the generative AI training course of UIFCE (UNAL).

## Quick start

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173).

## Published site

[https://its-camilo.github.io/capacitacion-ia-generativa/](https://its-camilo.github.io/capacitacion-ia-generativa/)

Deployment runs automatically with GitHub Actions on every push to `main`.

## Routes

| Route | Module |
|------|--------|
| `/estudiantes/fundamentos` | Session 1: Fundamentals for students |
| `/estudiantes/practica-mcp` | Session 2: MCP practice for students |
| `/estudiantes/practica-rag` | Session 3: RAG practice for students |
| `/estudiantes/practica-agentes` | Session 4: Agents practice for students |
| `/profesores` | Proposal for instructors: summary of the four sessions |
| `/profesores/fundamentos` | Session 1: Tasks, context, and assessment |
| `/profesores/rag` | Session 2: No-code RAG with NotebookLM |
| `/profesores/mcp` | Session 3: AI inside everyday work tools |
| `/profesores/agentes` | Session 4: Agents and workflows: a pilot for your class |

## Instructor session content

The content lives in `src/data/profesorSessions.js` and is edited without touching JSX. Each session has metadata, an agenda, objectives, and sections made of blocks:

| Block | Purpose |
|--------|----------------|
| `p` | Paragraph. Supports `**bold**`, `` `code` `` and `[links](https://…)`. |
| `list` / `numbered` | Bulleted or numbered lists. |
| `checklist` | Checklist with checkboxes. |
| `table` | Comparison table (`headers` + `rows`). |
| `compare` | Two columns side by side (`columns` with `title`, `tag`, `tone`, `items`). |
| `cards` | Cards with title, description, tag, and optional link. |
| `prompt` | Prompt block with a copy button. |
| `callout` | Notice (`tone: 'ok'` or `'warn'`). |
| `note` | Side note. |
| `links` | List of links with provider. |

To add a new session: create the entry in `profesorSessions`, add the route in `src/App.jsx`, and add the segment to `professorPhases` (`src/data/navigation.js`).

## Structure

```
├── src/
│   ├── components/   # Layout, Header, PhaseBar, per-module renderers
│   ├── pages/        # One page per module
│   └── data/         # Navigation and session content
├── public/
└── dist/             # Production build
```
