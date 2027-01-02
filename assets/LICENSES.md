
- public/assets/rocketbox/figurantes/*.low.glb (Male_Adult_01/04/08/12/14, Female_Adult_03/08/12/17): Microsoft Rocketbox, MIT (ver ../LICENSE-ROCKETBOX.md), via https://ch-bas.github.io/rocketbox-threejs/ (sha256 conferido com index.json).

- arte/: imagens 2D geradas com Codex (imagegen) para este jogo; marcas, times e lojas ficticios. neon-bar-do-ze.svg e calendario (grade) feitos por codigo.

## Mesa e tacos (tex/mesa-*, tex/taco-*)
- `mesa-madeira_diff.jpg`, `mesa-madeira_nor.jpg`: Poly Haven "rosewood_veneer_02" (CC0) https://polyhaven.com/a/rosewood_veneer_02
- `mesa-pano.jpg`, `mesa-uso.jpg`, `mesa-metal.jpg`: feitas aqui por conta, por `src/scene/table/assar-mesa.py` (originais)
- `taco-todos.*`, `taco-<id>.webp`, `taco-<id>-orm.jpg`, `taco-giz.webp`: feitas aqui por conta, por `src/scene/table/assar-tacos.py` (originais; so o numero 7 do taco da casa usa uma fonte do Windows, desenhada como imagem)
- Pinturas dos tacos Dragao, Onca e Mare (`src/scene/table/pinturas/dragao.webp`, `onca.webp`, `mare.webp`, aplicadas em `taco-dragao`, `taco-onca`, `taco-mare`): geradas com o Codex (geracao de imagem) para este jogo em 31/12/2026; originais, sem marca, artista ou personagem real
- Pintura da flecha desses tres (`src/scene/table/pinturas/frente-*.webp`): figuras geradas com o Codex (geracao de imagem) para este jogo em 1/1/2027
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

Musicas da jukebox, Creative Commons Atribuicao 3.0 (CC BY 3.0, https://creativecommons.org/licenses/by/3.0/). Mudancas: primeiros 3 min 20 s, volume igualado, fim sumindo em 5 s; no celular (assets/m/) em mono. O credito aparece em Ajustes, no som:
- samba-dois.ogg: "Samba 2 (Instrumental)", Marcello Correa e Castro, 2017. https://www.jamendo.com/track/1580057 (copia com a licenca: archive.org, jamendo-179691)
- gato-do-sul.ogg: "South Cat", Sam Goldman, 2017. https://www.jamendo.com/album/173985 (licenca escrita no proprio arquivo)
- abacaxi.ogg: "Suco de Abacaxi", Guifrog, 2019. https://freemusicarchive.org/music/Guifrog/Suco_de_Abacaxi/Guifrog_-_Suco_de_Abacaxi

Originais deste projeto: as cordas dos avisos, o chiado do taco na mao e o eco da sala em src/audio/synth.js.

## Cenario do bar (tex/bar-*)
- bar-tijolo-* (red_brick), bar-madeira-* (dark_wood), bar-forro-* (roof_planks), bar-tampo-* (wood_table_worn): Poly Haven (polyhaven.com), CC0, 1K convertidas para webp.
- bar-metal-rug.webp: ambientCG Metal009 (ambientcg.com), CC0.
- bar-rua.bin e bar-rua-leve.bin: a rua atras do vidro, geometria e luz feitas por codigo para este jogo (src/scene/bar/rua-malha.mjs e assar-rua.mjs). bar-rua.webp: letreiros, placas e cartazes desenhados por codigo (nomes ficticios) + interiores de arte/rua-interiores.webp, gerados com Codex (imagegen) para este jogo. bar-luz.bin: luz assada por src/scene/bar/assar-luz.mjs.

## Maos (maos/)
- `rafael.*`, `zeze.*`, `camila.*` (malha .bin, poses .json, texturas -cor/-nor/-orm.webp): feitas aqui por `src/people/corpo/gerar/`, sobre material do **MakeHuman** (CC0 1.0, https://github.com/makehumancommunity/makehuman, `LICENSE.ASSETS.md`): a mao da malha base (`data/3dobjs/base.obj`), pesos (`data/rigs`), formas `caucasian-*`, `universal-*` e `l-hand-fingers-*` (`data/targets`).
  - Detalhes de mao e punho: pacotes `hands01` (autores jujube e Mindfront) e `arms01` (Mindfront), CC0, https://static.makehumancommunity.org/assets/assetpacks/hands01.html
  - Cor da pele: recorte das maos de `young_lightskinned_male`, `old_lightskinned_male` e `young_lightskinned_female` do pacote `makehuman_system_assets`, CC0, mesma pagina.
  - As juntas, o tom da pele e o braco da Camila vem dos corpos Microsoft Rocketbox (MIT, ver ../LICENSE-ROCKETBOX.md).

## m/ (versão de celular)

Cópias menores dos arquivos acima (texturas, modelos e sons), feitas por `tools/gerar-leve.mjs`. Cada uma segue a licença do original.

`maos-leves/` e `retratos/`: feitos a partir dos próprios arquivos do jogo (maos/ e rocketbox/), mesmas licenças deles.

`icone/` (ícone da tela inicial): desenhado por código para este jogo (bola 8 no pano), sem imagem de terceiros.
- `rocketbox/{Ze,Camila,Rafael}.mid.glb` e as versões em `m/`: cor, aspereza e roupa repintadas aqui por `tools/pintar-gente.py` sobre os próprios arquivos Rocketbox (MIT): íris desenhada, barba, manchas da pele e sombra das dobras. Nenhuma outra fonte.
