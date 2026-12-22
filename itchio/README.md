# Material de página do itch.io — Sobrevivente de Ondas: Floresta de Papel

Gerado em 2026-12-22, sem push/deploy. Gameplay e balanceamento intactos:
o código de captura vive em `tools/capture_itchio.gd` (+ `.tscn`), fora do
build, e `itchio/*` entrou no `exclude_filter` dos dois presets de export.
Verificação: export web antes/depois tem os mesmos 37 arquivos no `.pck`,
nenhum arquivo de captura/itchio dentro; só os bytes de
`.godot/uid_cache.bin` mudam (cache de UIDs do projeto). Auto-test segue
verde (`AUTO_TEST_OK`, mesmos números do README do jogo).

## Conteúdo

### `prompts-arte.md`
Bíblia visual (elenco, paleta hex do jogo, o que evitar) + 7 prompts em
inglês prontos para colar em outra IA de imagem, cada um com negative
prompt: capa 630×500 com título (gerar 1260×1000), capa/key art sem texto
1260×1000, banner 960×400 (gerar 1920×800), fundo/hero 1920×1080,
ícone/avatar 1024×1024, pôster vertical 1080×1920 e folha de personagens
1920×1080.

### `screenshots/` — 6 PNGs, 1080×1920 cada
Gameplay real de uma única partida (semente 7) jogada por piloto automático
que foge da horda, coleta estrelas e escolhe upgrades pela lógica normal do
jogo — sem spawn encenado e sem cura invisível. A captura só escolhe o
momento do clique (inimigos no enquadramento).

| Arquivo | Momento da partida |
|---|---|
| `01-menu.png` | Menu (título, elenco, botão JOGAR) |
| `02-inicio.png` | ~0:21, página 1, primeiras formigas e aviões |
| `03-horda.png` | ~2:46, página 6, 45 inimigos vivos, nível 9 |
| `04-levelup.png` | ~1:26, "NÍVEL 6! Escolha uma dobra nova" (3 cartas) |
| `05-chefe-tesoura-mestra.png` | ~2:09, página 5, Tesoura-Mestra no quadro + barra dela |
| `06-derrota.png` | ~2:57, "A TESOURA CORTOU" (piloto parou de se mexer e a horda cobrou) |

### `video/`
- `sobrevivente-de-ondas-gameplay.mp4` — 26,5s, 720×1280, 30fps, H.264+AAC
  (com som do jogo), ~13 MB. Gravado com o movie maker do Godot
  (`--write-movie --fixed-fps 30`) a partir de uma partida real
  pré-simulada até 2:24 (página 5, barra da Tesoura-Mestra no fim): a
  chefona morre, vira a página 6, a horda cresce de ~16 para ~44 vivos,
  estrelas voando para a Rá e um level-up com as 3 cartas no meio.
- `sobrevivente-de-ondas-gameplay.gif` — trecho de 9s (horda + level-up),
  320×568, 10fps, ~4,6 MB, para embutir na descrição da página.

## Como recapturar

```sh
# screenshots (1080x1920)
xvfb-run -a godot --path . --resolution 1080x1920 \
  res://tools/capture_itchio.tscn -- --capture-shots --seed=7 --out=$PWD/itchio/screenshots
# vídeo (depois aparar 0,8s do bake inicial e converter com ffmpeg)
xvfb-run -a godot --path . --resolution 720x1280 \
  --write-movie /tmp/raw.avi --fixed-fps 30 \
  res://tools/capture_itchio.tscn -- --capture-video --seed=7
```

## O que ainda falta

Conta no itch.io (e página do jogo criada), decisão de localização EN do jogo/página e o zip padrão do build web (`index.html` na raiz do zip) para upload.
