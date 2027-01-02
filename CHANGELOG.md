# Changelog

## Unreleased

### Mudanças técnicas

- Cópia do adaptador de terminal atualizada para a 3.1.0; o código usado é o mesmo, com o número novo.

## 0.5.0 — 2027-01-01

### Mudanças de negócio
- Lançar versão passa a ter aprovação: um pedido de integração leva a `develop` para a release antes de a versão existir, e a versão publicada sai sempre da `main`.

### Mudanças técnicas
- Configuração do Cursor e do Codex removida; o repositório atende só o Claude Code e o Pi.
- A automação do GitHub ficou só com a abertura de pedidos de integração e o versionamento; segredos continuam verificados no Actions, por o repositório ser público.
- Automação de versão no GitHub Actions passa ao fluxo com aprovação, com fechamento automático do changelog e branches `ajuste/` e `retorno/`.

## 0.4.0 — 2026-12-24

### Themes

- On load, the extension copies the terminal adapter's color themes to `<agent-dir>/themes/` and lists them in the running session, so they appear in `/settings` without a separate install. It never selects a theme or overwrites an edited one; `PI_DESIGN_THEMES=off` skips the copy.

### Terminal adapter

- The vendored adapter moves to `@inteiro/terminal` 2.0.1. Only the bundled color themes change: softer surfaces and text.
- The vendored adapter moves to `@inteiro/terminal` 2.0.0-rc.1 (`6a1bd7d`). The focused row gets the host selection background (`selectedBg`) across the width; Save is painted as a real effect (`bashMode`, bold) and the other buttons as choices (`accent`); the empty search line no longer appears above the list and only shows while a filter is active.

### Open source

- Added `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, issue and pull request templates, and `SECURITY.md` with private vulnerability reporting.
- README reorganized with the same sections in English and Brazilian Portuguese.
- The project is now licensed under MIT (`LICENSE`); `package.json` declares `license`, `repository`, `bugs` and `homepage`.

The version in package.json is unchanged; nothing was published.

### Changed

- `/cost` runs on a vendored copy of a Pi settings adapter (`vendor/inteiro-terminal`, plain ESM,
  `"patches": []`, provenance and hashes in `VENDOR.json`, notice in `vendor/THIRD_PARTY_NOTICES.md`).
  `lib/settings-panel.ts` was removed; `index.ts` imports the adapter statically and hands it to
  the extension.
- The panel opens without waiting for the ledger. Spend, price coverage and active limits appear in
  the header and in read-only rows as soon as the local state is read; Enter on those rows rereads
  it, and Esc cancels the read.
- Budgets are three settings (project, task, session): No limit or a hard amount (USD 0.50, 1.00,
  5.00, 20.00, 100.00), soft warning at 80%. A value set outside the panel stays selectable and is
  kept as is, including a custom soft limit.
- Yes/no settings switch with one Enter. Local models are a multiselect (Space, then Enter) whose
  candidates come from `/scoped-models`.
- Settings locked by the global policy are shown with `[source: global policy]` instead of being
  hidden, and are never written.
- In an untrusted project the language row is locked (`[locked: project trust]`) instead of
  accepting a preview that could not be saved.
- Ctrl+S keeps the panel open. Esc during a save cancels it through the AbortSignal and keeps the
  draft; a save that cannot be confirmed is checked against storage before writing again.
- Session shutdown closes an open panel and waits for the save or read it started.
- The language preview switches every text, including the adapter's keys, hints and dialogs.
  Below 40×12 the panel asks for a bigger terminal.
- Peer ranges are `>=1.5.2 <1.7.0` instead of `*`; `@earendil-works/pi-tui` 1.6.0 is a
  devDependency for the panel tests; `engines.node` is `>=22.19.0` (required by pi-tui 1.6.0) and
  CI runs Node 22 and 24.

### Fixed

- A Ctrl+S that writes the settings and then fails (or is cancelled with Esc) while writing the
  language no longer reports the whole draft as unsaved: the settings already written become the
  saved baseline, only the language stays in the draft, and a second Esc discards only it.
- A slow first state read no longer replaces a newer refresh (Enter on Spend, Price coverage or
  Active limits) in the rows and the header.
- The degraded `/cost` text (no panel module, no custom screen, overlay failure) follows the saved
  language: English by default, pt-BR when chosen, without mixing the two.
- The closing summary is rendered in the saved language, so its lines no longer mix the language
  previewed at save time with the final one.

### Removed

- The unused `runDashboard` screen, its host-export table and `test-support/fake-tui.mjs`.
- The design-system mark files under `docs/assets/` and their mention in the README.

### Tests

- The panel tests drive the real adapter by terminal bytes with the real pi-tui keybindings:
  keyboard, Ctrl+S, Esc Esc, cancellation, late results, disk failure, English and pt-BR,
  40/80/120 columns with Unicode. `test/vendor.test.mjs` checks the vendored hashes without an IDS
  checkout.
- `npm run smoke` loads a staged, installed-like copy of the package with the loader of the
  installed Pi 1.6.0.

### Mudanças técnicas
- O GitHub Actions passou a rodar só verificações curtas; testes e build ficam no Jenkins.
- Merges com texto livre e reversões não travam mais o versionamento automático.

## 0.3.0 — 2026-11-27

### Mudanças de negócio
- Contabilidade local do custo das chamadas de modelo por sessão, tarefa e projeto, com limites que avisam ou bloqueiam novas chamadas.

### Mudanças de experiência
- Comando `/cost` com painel, sugestões de argumentos com tarefas e modelos reais, exportação e conciliação com a fatura.

### Mudanças técnicas
- Extensão para o Pi com estado em arquivos locais.
- Padrão do harness, verificação de segredos e versionamento automático.
