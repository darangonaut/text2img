# Text → Obrázok

Mini nástroj, ktorý premení dlhý text na pekný obrázok a tým **obíde znakové limity** sociálnych sietí (X, Discord a spol.). Namiesto textu pošleš obrázok — do obrázka sa zmestí textu koľko chceš.

Celé to beží **v prehliadači**. Žiadny backend, žiadne ukladanie textu, žiadne závislosti.

👉 **Živá ukážka:** https://text2img.markuska.cz · zrkadlo na https://darangonaut.github.io/text2img/

## Funkcie

- 🎨 **10 tém** — Light, Dark, Dim, Sepia, Terminal, Paper + 4 gradienty (Ocean, Sunset, Forest, Grape)
- ✍️ **Markdown režim** — voliteľne vyrenderuje nadpisy, **tučné**, *kurzívu*, `kód`, code bloky, citácie, zoznamy, odkazy a oddeľovače
- 🔍 **Retina 2× rendering** — text je ostrý aj na mobile a HiDPI displejoch
- 📐 **Plné ovládanie** — veľkosť písma, šírka obrázka, okraj, riadkovanie, font (sans / serif / mono), zarovnanie
- 📏 Výška obrázka sa sama prispôsobí množstvu textu
- 🔗 **Podpis / pätička** (napr. `@meno`)
- ⬇️ **Stiahnuť PNG** alebo **Kopírovať obrázok** priamo do schránky (Cmd/Ctrl+V do X/Discordu)
- 🧠 **Inteligentné zalamovanie** — rešpektuje odseky aj tvrdo zlomí dlhé URL, nič sa neoreže

## Markdown — podporovaná syntax

| Zápis | Výsledok |
|---|---|
| `# `, `## `, `### ` | Nadpisy troch úrovní |
| `**text**`, `__text__` | Tučné |
| `*text*` | Kurzíva |
| `***text***` | Tučné + kurzíva |
| `~~text~~` | Prečiarknuté |
| `` `code` `` | Inline kód |
| `` ``` `` blok `` ``` `` | Code blok |
| `> citácia` | Citácia |
| `- ` / `* ` / `1. ` | Zoznamy (odrážkové aj číslované) |
| `[text](url)` | Odkaz |
| `---` | Vodorovný oddeľovač |

> Poznámka: jednoduché `_` sa zámerne neberie ako kurzíva (aby `snake_case` neprešlo do kurzívy) — používaj `*` / `**`. Tabuľky a obrázky parser zatiaľ nerieši.

## Použitie

Stačí otvoriť `index.html` v prehliadači — to je celá appka. Žiadny build, žiadna inštalácia.

```bash
git clone https://github.com/darangonaut/text2img.git
cd text2img
open index.html   # macOS; inde otvor súbor v prehliadači
```

## Technológie

Čistý HTML + CSS + JavaScript. Text sa renderuje cez `<canvas>` 2D API; markdown parsuje vlastný malý parser (bez knižníc). Export cez `canvas.toDataURL` / `canvas.toBlob` + Clipboard API.

## Licencia

MIT
