[README.md](https://github.com/user-attachments/files/36854269/README.md)
# B-Corp Terminal — The Isle Completionist Checklist

A fan-made completionist checklist for the Roblox game **The Isle**, wrapped in an old CRT terminal ("B-Corp Terminal"): green on black, scanlines, a closing and opening eye.

Track your **badges, titles, collectibles and lost files**, explore the **schematics** like a file explorer and plan routes on an **interactive island map**. Everything runs in your browser. No account, no server, no tracking.

**Languages:** English · Português (switch in ⚙ settings, or with the `language pt|en` command)

> Fan project, not affiliated with Badorkbee or Roblox. Data is based on the community wiki (CC BY-SA), see [Credits](#credits).

---

## English

### Features

- **Four checklists + an All tab:** Badges, Titles, Collectibles and Lost Files, each with image, how-to-obtain text from the wiki and a link to the wiki page.
- **Progress saved in your browser** with a total bar and per-tab counters. Unobtainable and optional (Robux) items are shown but don't count toward the 100%.
- **Automatic titles:** titles that depend on badges check themselves when you check the requirements, with an "unlocked" notice.
- **Filters and sorting:** A–Z, in-game sorting (the game's own order), difficulty, unfinished first, title category and a colour-coded region filter.
- **Difficulty meter** (20–100%) on badges, titles and collectibles.
- **Player card:** display name, Roblox avatar lookup and an equippable rank title.
- **Collapsible groups, uniform item height and 4 zoom levels** (buttons or `Ctrl +` / `Ctrl −`).
- **`execute schematics`:** a file-explorer window with folders (Journals, Schematics, Reports, Found, Recordings, ???), thumbnails and an icon/list view.
- **`execute island`:** an interactive map with all 51 locations, 92 collectibles and 33 lost files. Tools: pin, route, ruler, freehand marker, eraser, layers and a saved plan. Full screen with `F`.
- **Shortcut dock** (unlocked after your first `execute`): terminal / lost files / map, also on `Alt+1`, `Alt+2`, `Alt+3`.
- **CRT effects** (can be turned off with the ▭ button; ☼ controls glow): scanlines, vignette, glare, grain, RGB dots, power-on animation. Respects *reduced motion*.
- **Sounds** with volume controls (⚙) and a mute button (🕫).
- **Mobile friendly:** full-screen layout, bottom shortcut bar, larger tap targets, works in landscape.

### Running it

It is a static site, so no build step and no dependencies.

1. Download or clone the repository.
2. Open `index.html` in a browser (keep the `img/` and `sfx/` folders next to it).

To host it, any static host works, for example **GitHub Pages**: *Settings → Pages → Deploy from a branch → `main` / root*.

> Avatar lookup uses a public Roblox proxy and may fail depending on your network or browser. You can always set a display name with `nick <name>` and choose an image by clicking the avatar square.

### Commands

Type in the search bar (anything that isn't a command is a search).

| Command | What it does |
|---|---|
| `help` | List commands |
| `tab <name>` | Switch tab (`all`, `badges`, `collectibles`, `lostfiles`, `titles`) |
| `find <text>` / `clear` | Filter items / clear the filter |
| `export` / `import` | Copy your progress as JSON / paste it back |
| `reset` | Erase progress and titles |
| `greenlit` / `undo` | Check everything obtainable / revert the last `greenlit` or `reset` |
| `nick <name>` | Set the display name by hand |
| `user <name>` / `avatar` | Change the Roblox name / fetch the avatar again |
| `execute schematics` / `execute island` | Open the file explorer / the map |
| `patchnotes` | Open the update notes |
| `language pt` / `language en` | Change the language |

### Data and storage

Your progress, settings and map plan live in your browser's `localStorage`. Clearing site data erases them, so use `export` to keep a backup.

### Project structure

```
index.html     # the whole app: HTML, CSS, JS and data (single file)
img/           # item images, schematics, map
sfx/           # sound effects
```

The checklist data is the `DATA` array inside `index.html` (items with `id`, `name`, `note`, `img`, `src`, and optional `region`, `diff`, `kind`, `needs`...). Update notes live in `PATCHES`, translations in the `EN` dictionary (keys are the Portuguese source strings).

### Credits

- Item data and descriptions: the [Badorkbee Games wiki (The Isle)](https://badorkbee-games.fandom.com/wiki/Isle), text under **CC BY-SA**.
- *The Isle* is a game on Roblox. All game names, art and trademarks belong to their owners.
- Terminal look, code and icons: made for this project.

### License

_Add your license here (for example MIT for the code). Wiki-derived text remains under CC BY-SA._

---

## Português

Checklist de completista, feito por fã, para o jogo **The Isle** do Roblox, no estilo de um terminal antigo de tubo ("B-Corp Terminal"): verde no preto, listras de monitor e um olho que abre e fecha.

Acompanhe seus **badges, títulos, colecionáveis e lost files**, explore os **schematics** como num explorador de arquivos e planeje rotas no **mapa interativo da ilha**. Tudo roda no navegador, sem conta, sem servidor e sem rastreamento.

**Idiomas:** English · Português (troque em ⚙ configurações ou pelo comando `language pt|en`)

> Projeto de fã, não afiliado à Badorkbee nem ao Roblox. Os dados vêm da wiki da comunidade (CC BY-SA), veja os [Créditos](#créditos).

### Recursos

- **Quatro listas + aba All:** Badges, Titles, Collectibles e Lost Files, com imagem, texto de como obter (da wiki) e link da wiki.
- **Progresso salvo no navegador**, com barra total e contador por aba. Itens não obtíveis e opcionais (Robux) aparecem, mas não contam no 100%.
- **Títulos automáticos:** títulos que dependem de badges se marcam sozinhos, com aviso de desbloqueio.
- **Filtros e ordenação:** A–Z, in-game sorting (a ordem do jogo), dificuldade, não concluídos primeiro, categoria dos títulos e filtro de região colorido.
- **Medidor de dificuldade** (20–100%) em badges, títulos e colecionáveis.
- **Cartão do jogador:** nome de exibição, busca do avatar do Roblox e título de rank equipável.
- **Grupos recolhíveis, itens com altura uniforme e 4 níveis de tamanho** (botões ou `Ctrl +` / `Ctrl −`).
- **`execute schematics`:** janela de explorador de arquivos com pastas (Journals, Schematics, Reports, Found, Recordings, ???), miniaturas e visualização em ícones ou lista.
- **`execute island`:** mapa interativo com os 51 locais, 92 colecionáveis e 33 lost files. Ferramentas: pin, rota, régua, marcador à mão livre, borracha, camadas e planejamento salvo. Tela cheia com `F`.
- **Barra de atalhos** (liberada após o primeiro `execute`): terminal / lost files / mapa, também em `Alt+1`, `Alt+2`, `Alt+3`.
- **Efeitos de monitor** (desligáveis no botão ▭; ☼ controla o brilho): listras, vinheta, reflexo, granulado, pontinhos RGB e animação de ligar. Respeita *movimento reduzido*.
- **Sons** com volume nas configurações (⚙) e botão de mudo (🕫).
- **Boa no celular:** tela cheia, barra de atalhos embaixo, botões maiores, funciona deitado.

### Como usar

É um site estático: sem build e sem dependências.

1. Baixe ou clone o repositório.
2. Abra o `index.html` no navegador (mantenha as pastas `img/` e `sfx/` ao lado).

Para publicar, qualquer hospedagem estática serve, por exemplo o **GitHub Pages**: *Settings → Pages → Deploy from a branch → `main` / raiz*.

> A busca do avatar usa um proxy público do Roblox e pode falhar conforme a rede ou o navegador. Você pode definir o nome com `nick <nome>` e escolher uma imagem clicando no quadrado do avatar.

### Comandos

Digite na barra de pesquisa (qualquer texto que não seja comando vira busca).

| Comando | O que faz |
|---|---|
| `help` | Lista os comandos |
| `tab <nome>` | Troca de aba (`all`, `badges`, `collectibles`, `lostfiles`, `titles`) |
| `find <texto>` / `clear` | Filtra os itens / limpa o filtro |
| `export` / `import` | Copia seu progresso em JSON / cola de volta |
| `reset` | Apaga progresso e títulos |
| `greenlit` / `undo` | Marca tudo que é obtível / desfaz o último `greenlit` ou `reset` |
| `nick <nome>` | Define o nome de exibição na mão |
| `user <nome>` / `avatar` | Troca o nome do Roblox / busca o avatar de novo |
| `execute schematics` / `execute island` | Abre o explorador de arquivos / o mapa |
| `patchnotes` | Abre as notas de atualização |
| `language pt` / `language en` | Troca o idioma |

### Dados e armazenamento

Progresso, configurações e planejamento do mapa ficam no `localStorage` do navegador. Limpar os dados do site apaga tudo, então use `export` para guardar um backup.

### Estrutura

```
index.html     # o app inteiro: HTML, CSS, JS e dados (arquivo único)
img/           # imagens dos itens, schematics e mapa
sfx/           # efeitos sonoros
```

Os dados do checklist estão no array `DATA` dentro do `index.html` (itens com `id`, `name`, `note`, `img`, `src` e, opcionalmente, `region`, `diff`, `kind`, `needs`...). As notas de atualização ficam em `PATCHES` e as traduções no dicionário `EN` (as chaves são os textos originais em português).

### Créditos

- Dados e descrições dos itens: [wiki Badorkbee Games (The Isle)](https://badorkbee-games.fandom.com/wiki/Isle), texto sob **CC BY-SA**.
- *The Isle* é um jogo do Roblox. Nomes, artes e marcas do jogo pertencem aos seus donos.
- Visual de terminal, código e ícones: feitos para este projeto.

### Licença

_Coloque sua licença aqui (por exemplo MIT para o código). O texto derivado da wiki continua sob CC BY-SA._
