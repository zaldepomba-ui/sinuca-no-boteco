
- public/assets/rocketbox/figurantes/*.low.glb (Male_Adult_01/04/08/12/14, Female_Adult_03/08/12/17): Microsoft Rocketbox, MIT (ver ../LICENSE-ROCKETBOX.md), via https://ch-bas.github.io/rocketbox-threejs/ (sha256 conferido com index.json).

- arte/: imagens 2D geradas com Codex (imagegen) para este jogo; marcas, times e lojas ficticios. neon-bar-do-ze.svg e calendario (grade) feitos por codigo.

## Mesa e tacos (tex/mesa-*, tex/taco-*)
- `mesa-madeira_diff.jpg`, `mesa-madeira_nor.jpg`: Poly Haven "rosewood_veneer_02" (CC0) https://polyhaven.com/a/rosewood_veneer_02
- `mesa-pano.jpg`, `mesa-uso.jpg`, `mesa-metal.jpg`: feitas aqui por conta, por `src/scene/table/assar-mesa.py` (originais)
- `taco-cor.webp`, `taco-orm.jpg`, `taco-giz.webp`: feitas aqui por conta, por `src/scene/table/assar-tacos.py` (originais; as letras foram so desenhadas como imagem, com fontes do Windows)
- Pano, giz, corda, latao e numeros das bolas: gerados por codigo (src/scene/table/).

## Som (public/assets/som/)
Gravacoes CC0 1.0 (https://creativecommons.org/publicdomain/zero/1.0/), "The Designer's Choice UCS Collection" (Nicholas Judy e outros), no archive.org, recortadas/filtradas por src/audio/gerar/amostras.py:
- passo-*, arrumar, burburinho e as raspadas de giz dentro de batidas.flac: item `designers-choice-complete` (Billiards Cue Chalk; Footsteps On Concrete; Billiards Rack Em Up; Restaurant Or Bar Walla). https://archive.org/details/designers-choice-complete
- copo-*, brinde-*: item `designers-choice-collection-food-drink` (Pint Glass Set Down; Glass Toasts; mesma observacao). https://archive.org/details/designers-choice-collection-food-drink
- geladeira: item `Designers-Choice-Collection-Machines` (Frigidaire Mini Fridge). https://archive.org/details/Designers-Choice-Collection-Machines

Gravacoes CC0 1.0 do Freesound (licenca conferida na pagina de cada uma, https://freesound.org/s/<id>/), recortadas por src/audio/gerar/batidas.py:
- batidas.flac: 763601, 763602, 763603 (ChloePieterse); 675330 (craigsmith); 350918 (csaszi); 886454 (harrisonlace); 332472 (aifoon); 443052 (AmberdeMeillon); 379327 (13FPanska_Marval_Lukas); 709674 (rvdw2004); 404519 (JNi2); 204187 (reg7783); 655346 (jadevelloza); 441857 (Yarmonics); 365536 (Caitlin_100).
- rolar-pano, rolar-madeira: ruido com o espectro medido em 675330 (craigsmith). arrumar-2: 274566 (Sirkoto51).
- oh-1: 870650, ah-1: 870630 (CHallSmith); oh-2, ah-2: 488472 (IENBA); palmas: 462362 (Breviceps).

Dominio publico (Public Domain Mark 1.0):
- chuva: "rain on the window", Rissen/Hamburgo, radio aporee. https://archive.org/details/aporee_30986_35627

Originais deste projeto: bossa.ogg, choro.ogg, samba.ogg (composicao e render em src/audio/gerar/musica.py) e as cordas dos avisos, o chiado do taco na mao e o eco da sala em src/audio/synth.js.

## Cenario do bar (tex/bar-*)
- bar-tijolo-* (red_brick), bar-madeira-* (dark_wood), bar-forro-* (roof_planks), bar-tampo-* (wood_table_worn): Poly Haven (polyhaven.com), CC0, 1K convertidas para webp.
- bar-metal-rug.webp: ambientCG Metal009 (ambientcg.com), CC0.
- bar-rua.webp: imagem original gerada por IA para este jogo (sem marcas). bar-luz.bin: luz assada por src/scene/bar/assar-luz.mjs.

## Maos (maos/)
- `rafael.*`, `zeze.*`, `camila.*` (malha .bin, poses .json, texturas -cor/-nor/-orm.webp): feitas aqui por `src/people/corpo/gerar/`, a partir das maos dos proprios corpos Microsoft Rocketbox (MIT, ver ../LICENSE-ROCKETBOX.md): subdivididas, esculpidas (juntas, tendoes, veias, unhas) e pintadas por script. Nenhuma outra fonte.

## m/ (versão de celular)

Cópias menores dos arquivos acima (texturas, modelos e sons), feitas por `tools/gerar-leve.mjs`. Cada uma segue a licença do original.

`maos-leves/` e `retratos/`: feitos a partir dos próprios arquivos do jogo (maos/ e rocketbox/), mesmas licenças deles.
