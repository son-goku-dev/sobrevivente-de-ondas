# Prompts de arte — Sobrevivente de Ondas: Floresta de Papel (itch.io)

Prompts prontos para colar em outra IA de imagem (ChatGPT/DALL·E, Midjourney,
Stable Diffusion, Ideogram etc.). Cada prompt é completo e autossuficiente, em
inglês (as IAs de imagem entendem melhor), com título e explicação em português.
Se a ferramenta tiver campo separado de *negative prompt*, cole o bloco
"Negative prompt" nele; se não tiver, o próprio prompt já traz as proibições
principais no fim.

Dica prática: gere sempre no dobro do tamanho final e reduza depois. Se o
título sair com letra errada (acontece), use a versão sem texto (prompt 2) e
escreva o título por cima com a fonte **Titan One** (a mesma do jogo), em
`#2b2b30` com "DE ONDAS" em `#c0392b`, como no menu.

---

## Bíblia visual (resumo do que já existe no jogo)

**Elenco — só estes personagens, exatamente assim:**

- **Rá, a protagonista**: raposinha de papel kraft laranja (`#c47b3a`),
  focinho e peito creme, orelhas pontudas com interior escuro, patinhas
  pretas, rabo grande e volumoso com a **ponta vermelha** (`#c0392b`).
  Dobras de origami visíveis no corpo (facetas triangulares). Nos pés, um
  anel de carimbo vermelho no chão, como um alvo. Expressão determinada,
  fofa, nunca assustadora.
- **Formiga de papelão**: formiga marrom-segmentada (`#a97c50`), seis
  perninhas pretas, olhinhos bravos, carregando uma folhinha verde.
- **Tesoura enferrujada**: tesoura pequena de lâminas prateadas, anéis de
  dedo marrom-ferrugem, olhinhos bravos no parafuso central.
- **Gota de tinta**: gota preta de nanquim (`#2b2b30`) com brilho azul,
  boquinha vermelha emburrada, pezinhos pretos.
- **Caixa FRÁGIL**: caixa de papelão marrom com olhinhos bravos e um carimbo
  circular vermelho escrito "FRÁGIL".
- **Tesoura-Mestra (chefona)**: tesoura gigante de lâminas prateadas, anéis
  vermelhos grandes, **coroa de papel dourada**, olhar de vilã de desenho
  animado, anel de carimbo vermelho no chão ao redor dela.
- **Coletáveis/projéteis**: aviões de papel brancos com asa azul e bico
  vermelho; estrelas de papel dobradas (vermelha, azul, verde).
- **Cenário**: folha de caderno pautada creme (`#f3e9d2`), linhas azuis
  claras, margem vermelha vertical, pinheiros de origami verde-sálvia
  (triângulos com vinco central), pedaços de fita adesiva amarelada,
  carimbos vermelhos. Tudo parece recortado e colado numa folha.

**Paleta (hex do próprio jogo):**

| Uso | Hex |
|---|---|
| Papel (fundo) | `#f3e9d2` / claro `#fbf4e2` |
| Tinta (contorno/texto) | `#2b2b30` |
| Carimbo (vermelho) | `#c0392b` |
| Verde-sálvia (árvores) | `#7d9b6a` / escuro `#55703f` |
| Azul-papel | `#5b84ae` / escuro `#3f6288` |
| Kraft (Rá) | `#c47b3a` / escuro `#9a5a28` |
| Papelão (formiga/caixa) | `#a97c50` |

**Estilo**: ilustração vetorial limpa, formas chapadas com facetas de dobra
de papel, contorno escuro fino, sombra suave de papel colado, textura sutil
de fibra de papel. Fofo e legível em tamanho pequeno (thumbnail).

**Evitar sempre**: emoji; nuvem como protagonista (a nuvem é só a marca do
estúdio na tela de carregamento, não entra na arte do jogo); render 3D;
pixel art; anime; gradiente neon; foto realista; personagens inventados
(lobo, coelho, gosma verde etc.); texto inventado ou borrado; watermark;
"cards brancos com bordinha colorida" e outros clichês de AI slop; excesso
de detalhes miúdos que somem no thumbnail.

---

## 1. Capa principal do itch.io — 630×500 (gerar 1260×1000), com título

A capa é o thumbnail nas listagens: precisa ler em tamanho minúsculo. Rá
grande no centro, inimigos ao redor sem encostar nas bordas, título no terço
superior. Mantenha ~8% de margem de segurança em volta (o itch.io pode
recortar levemente em algumas grades).

**Prompt:**

```text
Game cover art, landscape 1260x1000 (aspect ratio 63:50), flat clean vector
illustration with visible origami paper folds and a subtle paper-fiber
texture, like cut paper glued onto a cream ruled notebook page (#f3e9d2)
with pale blue horizontal lines, one vertical red margin line, and sage
green origami pine trees (folded triangles with a center crease) in the
background.

Center of the image, large and heroic: a cute small origami fox made of
orange kraft paper (#c47b3a) with a cream muzzle and chest, pointy ears,
tiny black paws and a big bushy tail with a RED tip, standing inside a red
rubber-stamp ring drawn on the ground, determined brave expression, paper
planes (white with one blue wing and a red nose tip) swirling around her in
a spiral.

Surrounding her at a distance, smaller, a ring of cartoon stationery
enemies with angry eyes: brown cardboard ants carrying tiny green leaves,
small rusty scissors with silver blades and rusty brown finger rings,
black ink-drop creatures with a blue highlight and a grumpy red mouth, and
a brown cardboard box with a red circular stamp that reads "FRÁGIL".
Small folded paper stars in red, blue and green float between them.

Top third of the image: the game title in chunky rounded display
lettering, two lines, exactly this text and nothing else: first line
"SOBREVIVENTE" in near-black ink (#2b2b30), second line "DE ONDAS" in
stamp red (#c0392b). Below the title, a small red rubber-stamp rectangle
outline containing the words "FLORESTA DE PAPEL" in red capital letters,
slightly rotated like a real stamp.

Composition: title at the top, fox in the center, enemies forming a loose
circle, nothing important touching the edges, 8% safe margin all around,
readable as a tiny thumbnail, warm cream and sage palette with red accents,
soft paper drop shadows, children's picture-book charm, no photorealism.
```

**Negative prompt:**

```text
emoji, watermark, signature, logo, extra text, gibberish letters, blurred
text, 3D render, photorealistic, pixel art, anime, neon gradient, dark
background, scary horror, generic AI art, glossy plastic, cloud character,
wolf, rabbit, slime monster, busy cluttered background, cropped characters
at the edges
```

## 2. Capa/key art sem texto — 1260×1000 (plano B e reaproveitamento)

Mesma cena, sem título: serve para compor a capa manualmente (título em
Titan One por cima), para redes sociais e para a descrição da página.

**Prompt:**

```text
Key art illustration, landscape 1260x1000 (aspect ratio 63:50), flat clean
vector style with origami paper folds and subtle paper-fiber texture, cut
paper glued onto a cream ruled notebook page (#f3e9d2) with pale blue
lines, one vertical red margin line and sage green origami pine trees in
the background. NO text anywhere in the image.

A cute small origami fox of orange kraft paper (#c47b3a), cream muzzle and
chest, pointy ears, black paws, big bushy tail with a red tip, stands
bravely in the center inside a red rubber-stamp ring on the ground,
launching a swirling spiral of white paper planes with blue wings and red
nose tips. Around her, a loose ring of cartoon stationery enemies with
angry eyes keeps its distance: brown cardboard ants carrying green leaves,
small rusty scissors with silver blades, black ink-drop creatures with
grumpy red mouths, and one brown cardboard box stamped with a red circle
reading "FRÁGIL". Folded paper stars in red, blue and green sparkle in the
air. Behind the trees on the right side, the huge silhouette of a giant
pair of scissors wearing a golden paper crown looms playfully, red finger
rings, cartoon villain energy, not scary.

Leave calm empty ruled-paper space in the top third of the image for a
title to be added later. Warm cream, sage green and kraft palette with red
stamp accents, soft paper shadows, picture-book charm, readable at small
size, 8% safe margin, nothing cropped at the edges.
```

**Negative prompt:**

```text
text, letters, title, emoji, watermark, signature, 3D render,
photorealistic, pixel art, anime, neon, dark background, horror, generic
AI art, cloud character, extra invented animals, clutter, cropped edges
```

## 3. Banner da página — 960×400 (gerar 1920×800)

O banner fica no topo da página do jogo; o título da página aparece logo
abaixo, então o centro deve ficar calmo (só folha pautada e árvores) e a
ação vai para as laterais.

**Prompt:**

```text
Wide page banner illustration, 1920x800 (aspect ratio 12:5), flat clean
vector style, origami paper folds, subtle paper texture, a cream ruled
notebook page background (#f3e9d2) with pale blue horizontal lines, a
vertical red margin line near the left edge, sage green origami pine trees
scattered across the whole banner, small pieces of yellowed adhesive tape
in the corners, NO text anywhere.

Left side: a cute origami fox of orange kraft paper (#c47b3a) with cream
muzzle, black paws and a big tail with a red tip, running to the right
inside a red rubber-stamp ring, trailing a stream of white paper planes
with blue wings and red tips and small folded paper stars in red, blue
and green.

Right side: a comical chasing crowd of cartoon stationery enemies with
angry eyes: brown cardboard ants carrying green leaves, small rusty
scissors with silver blades, black ink-drop creatures with grumpy red
mouths, and a brown cardboard box with a red "FRÁGIL" stamp, all running
to the right after the fox, motion lines drawn like pencil strokes.

Center of the banner: calm empty ruled paper with only two small origami
trees, plenty of negative space. Warm cream, sage and kraft palette, red
accents, soft paper shadows, cheerful picture-book mood, nothing important
cropped at the edges.
```

**Negative prompt:**

```text
text, letters, emoji, watermark, signature, 3D render, photorealistic,
pixel art, anime, neon gradient, dark background, horror, generic AI art,
cloud character, busy center, cropped characters
```

## 4. Fundo/hero da página — 1920×1080, discreto

Para usar como fundo da página do itch.io (atrás do texto) ou hero da
descrição. Precisa ser clarinho e sem contraste no centro para o texto da
página continuar legível.

**Prompt:**

```text
Background illustration, 1920x1080 (16:9), very light and low contrast,
flat vector style with origami paper folds: a cream ruled notebook page
(#f3e9d2) filling the whole frame, pale blue horizontal lines, one
vertical red margin line on the left, sage green origami pine trees
(folded triangles with center crease) of different sizes scattered mainly
near the edges and corners, a few tiny folded paper stars in muted red,
blue and green, two small pieces of yellowed adhesive tape, one faint red
rubber-stamp ring near a bottom corner, subtle paper-fiber texture.

The center 60% of the image is almost empty calm ruled paper so that page
text stays readable on top of it. No characters, no animals, no text, no
letters. Soft, warm, quiet, like the inside cover of a school notebook.
```

**Negative prompt:**

```text
characters, animals, text, letters, emoji, watermark, dark colors, high
contrast, 3D render, photorealistic, pixel art, anime, neon, busy center,
vignette black edges
```

## 5. Ícone/avatar — 1024×1024

Para avatar do jogo/perfil, favicon e qualquer lugar quadrado. Só o rosto da
Rá, grande, dentro do carimbo vermelho — lê bem até em 64×64.

**Prompt:**

```text
Square game icon, 1024x1024, flat clean vector illustration, origami
paper folds, subtle paper texture. Centered bust portrait of a cute
origami fox made of orange kraft paper (#c47b3a): cream muzzle and chest,
pointy ears with dark tips, big friendly determined eyes, tiny black nose,
and her big bushy tail with a red tip curling up beside her face. She sits
inside a thick red rubber-stamp circle (#c0392b) on a cream ruled notebook
paper background (#f3e9d2) with pale blue lines and two tiny sage green
origami pine trees in the bottom corners. One small white paper plane with
a blue wing and red tip flies near her ear, one small red folded paper
star near the other. Bold simple shapes, thick readable silhouette, soft
paper shadow, NO text, generous margin inside the square, adorable
picture-book style.
```

**Negative prompt:**

```text
text, letters, emoji, watermark, signature, 3D render, photorealistic,
pixel art, anime, realistic fox fur, neon, dark background, generic AI
art, cloud character, thin delicate lines, clutter
```

## 6. Pôster vertical (key art mobile) — 1080×1920

Arte vertical completa do elenco, para divulgação (stories, página do
portal, press kit). A Tesoura-Mestra gigante ao fundo dá a escala de chefe.

**Prompt:**

```text
Vertical poster illustration, 1080x1920 (9:16), flat clean vector style,
origami paper folds, subtle paper-fiber texture, cut paper glued onto a
cream ruled notebook page (#f3e9d2) with pale blue lines, a vertical red
margin line, and a forest of sage green origami pine trees.

Lower half, foreground: a cute small origami fox of orange kraft paper
(#c47b3a), cream muzzle and chest, black paws, big bushy tail with a red
tip, standing inside a red rubber-stamp ring, looking up bravely, a
spiraling stream of white paper planes with blue wings and red tips rising
from her toward the top of the poster, folded paper stars in red, blue and
green sparkling along the spiral.

Middle ground, around the fox: cartoon stationery enemies with angry eyes
closing in — brown cardboard ants carrying green leaves, small rusty
scissors with silver blades, black ink-drop creatures with grumpy red
mouths, a brown cardboard box with a red "FRÁGIL" stamp.

Upper half, background, huge and playful: a giant pair of scissors with
silver blades, big red finger rings and a golden paper crown, cartoon
villain grin, towering over the origami trees like a final boss, red
rubber-stamp ring on the ground beneath it. Leave calm empty ruled-paper
space at the very top for a title. NO text anywhere. Warm cream, sage and
kraft palette, red accents, soft paper shadows, picture-book charm, clear
silhouettes, nothing cropped at the edges.
```

**Negative prompt:**

```text
text, letters, title, emoji, watermark, signature, 3D render,
photorealistic, pixel art, anime, neon, dark horror mood, realistic
scissors photo, generic AI art, cloud character, clutter, cropped edges
```

## 7. Folha de personagens (press kit / descrição da página) — 1920×1080

Elenco isolado em fila, para recortar e usar na descrição da página, em
posts e no press kit. Fundo creme liso facilita o recorte (transparência de
IA de imagem costuma falhar; recorte depois, se precisar).

**Prompt:**

```text
Character lineup sheet, 1920x1080 (16:9), flat clean vector illustration,
origami paper folds, subtle paper texture, plain solid cream background
(#fbf4e2) with only very faint notebook lines at the bottom, soft oval
paper shadow under each character, generous spacing between characters,
all characters full-body, facing the viewer, same cute picture-book style,
NO text, NO labels, NO names.

From left to right, exactly these six characters and no others:
1) a cute origami fox of orange kraft paper (#c47b3a), cream muzzle and
chest, pointy ears, black paws, big bushy tail with a red tip, standing
inside a small red rubber-stamp ring;
2) a brown cardboard ant with six black legs and angry eyes carrying a
tiny green leaf;
3) a small rusty pair of scissors with silver blades, rusty brown finger
rings and angry eyes on the central screw;
4) a black ink-drop creature with a blue highlight, grumpy red mouth and
tiny black feet;
5) a brown cardboard box with angry eyes and a red circular stamp reading
"FRÁGIL";
6) a giant pair of scissors with silver blades, big red finger rings, a
golden paper crown and a cartoon villain grin, noticeably taller than the
others.
A few small folded paper stars in red, blue and green and one white paper
plane with a blue wing float in the empty spaces. Warm cream, sage, kraft
and red palette, bold simple shapes.
```

**Negative prompt:**

```text
text, labels, names, letters (except the FRÁGIL stamp), emoji, watermark,
signature, 3D render, photorealistic, pixel art, anime, neon, dark
background, extra characters, duplicate characters, cloud character,
generic AI art, clutter
```

---

## Observações de uso no itch.io

- **Capa**: 630×500 é o tamanho que o itch.io pede; ele aceita maior e
  reduz. Suba o arquivo gerado em 1260×1000 (ou reduza para 630×500).
- **Banner**: 960×400 é a referência; subir em 1920×800 mantém nitidez em
  tela retina.
- **Fundo da página**: o itch.io permite imagem de fundo no tema da página;
  a arte do prompt 4 foi pensada para não brigar com o texto.
- Se um dia sair a localização em inglês, o título da capa vira a única
  troca de texto no prompt 1 (o resto da arte não tem texto, fora o carimbo
  "FRÁGIL", que é piada visual e pode ficar).
