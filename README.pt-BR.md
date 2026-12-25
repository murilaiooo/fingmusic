<p align="center"><img src="docs/images/banner.pt-BR.png" alt="Banner do Fingmusic: cordas de luz vibrando ao lado do nome do projeto" width="100%"></p>

<p align="center"><a href="README.md">English</a> · <b>Português</b></p>

# Fingmusic

Um instrumento musical que roda no navegador. Você toca cordas de luz com os dedos, o mouse, o teclado ou com as mãos no ar, pela câmera. Todo som é sintetizado na hora: não há nenhum sample de áudio no projeto.

**[Toque agora em fingmusic.netlify.app](https://fingmusic.netlify.app)**

Dá para instalar como PWA, e o iPhone com Safari foi a prioridade do projeto.

![Modo livre, com uma sequência de cordas da harpa vibrando enquanto a banda automática toca](docs/images/play.webp)

## Recursos

### Tocar livremente, com banda de acompanhamento

Escolha o tom e a escala, e todas as cordas já ficam afinadas. Os acordes da escala, a jam automática (bateria, baixo e acordes em 8 estilos), o arpejador sincronizado, o metrônomo e o tap tempo ficam a um toque.

### 37 instrumentos

Harpas, violões, guitarras, baixos, teclas, percussão melódica, sintetizadores e baterias. Cada família tem sua própria superfície: cordas para deslizar, braço de baixo para puxar, teclas e pads. Técnicas como slap, palm mute, harmônicos, bend e hammer-on dependem de como você toca a corda.

| Baixo slap | Piano |
|---|---|
| ![Baixo slap com cordas horizontais vibrando depois do toque](docs/images/bass.webp) | ![Piano em teclas largas e coloridas, com o nome das notas](docs/images/piano.webp) |

![Seletor de instrumentos com harpas, violões e guitarras](docs/images/instruments.webp)

### 14 pedais e 12 presets

Octaver, compressor, wah, overdrive, distorção, bitcrusher, EQ, filtro, chorus, flanger, phaser, tremolo, delay sincronizado ao andamento e reverb.

![Painel de pedais com octaver, compressor, wah e overdrive](docs/images/pedals.webp)

### Aprender seguindo as luzes

O instrumento mostra onde e quando tocar. São 45 itens prontos (músicas em domínio público com arranjos originais, composições próprias, grooves, lições de técnica e percepção) e 6 formas de praticar, de "só ouvir" até a apresentação completa. Também dá para importar arquivos MIDI e lições em JSON.

| Lição passo a passo | Biblioteca |
|---|---|
| ![Lição de Ode à Alegria esperando a próxima nota, com a corda certa em destaque](docs/images/learn.webp) | ![Biblioteca com busca, categorias e lista de músicas](docs/images/library.webp) |

### Genius: jogo da memória no instrumento

Observe, escute e repita a sequência. São 11 modos, 4 dificuldades, desafio do dia e códigos para desafiar amigos.

![Genius mostrando uma sequência, com uma corda acesa e a mensagem "Observe e escute"](docs/images/genius.webp)

### Estúdio

Looper com pistas, contagem, overdub, quantização, mute, solo, volume e pan, além de sequenciador por passos, piano roll e 12 padrões de bateria. As sessões ficam salvas no aparelho e podem ser exportadas em WAV e MIDI.

![Painel de pistas do Estúdio com bateria, baixo e acordes de uma jam funk](docs/images/studio.webp)

### Criar e experimentar

Desenhe seu próprio instrumento de cordas na tela, escreva lições ou monte desafios do Genius. No Playground, emissores soltam orbes que tocam as cordas no tempo da música.

| Desenhar um instrumento | Playground |
|---|---|
| ![Sete cordas desenhadas à mão, cada uma com sua nota](docs/images/create.webp) | ![Quatro emissores soltando orbes entre as cordas, com controle de gravidade](docs/images/playground.webp) |

### No celular ou no ar

<img src="docs/images/mobile.webp" alt="Fingmusic na tela de um celular, com as cordas vibrando" width="260" align="right">

O layout se adapta ao celular em pé. No modo câmera, você faz uma pinça para tocar, passa os dedos pelas cordas e usa a altura da outra mão para controlar um efeito. O vídeo é processado no próprio aparelho e nunca é enviado; o modelo que reconhece as mãos é baixado no primeiro uso.

<br clear="right">

## Rodar localmente

É preciso ter o Node.js 22.

```bash
npm install
npm run dev        # http://localhost:5173
```

| Comando | O que faz |
|---|---|
| `npm run build` | Gera `dist/`, com o service worker |
| `npm run preview` | Serve o build em `http://localhost:4173` |
| `npm test` | Roda os testes unitários (Vitest) |
| `npm run icons` | Recria ícones e telas de abertura a partir de `public/icons/icon.svg` |

A câmera exige HTTPS ou `localhost`. Para testar no celular, use o site publicado ou coloque o preview atrás de um túnel HTTPS.

### Atalhos de teclado

| Teclas | Ação |
|---|---|
| `A S D F G H J K L Ç` e `Q W E R T Y U I O P` | Tocar notas |
| `Shift` / `Alt` | Mais forte / mais suave |
| `Z` / `X` | Oitava ou posição |
| `1` a `7` | Acordes |
| `Espaço` | Tocar ou pausar |
| `.` | Gravar |
| `M` | Metrônomo |
| `Ctrl+Z` | Desfazer |

## Como é feito

Módulos JavaScript puros, Web Audio e Canvas, empacotados com Vite. Não há dependências npm em tempo de execução.

```text
src/
  audio/         síntese, efeitos e motor de áudio
  instruments/   catálogo de instrumentos e presets de pedais
  surfaces/      cordas, braço, teclas, percussão, pads, theremin
  modes/         tocar, aprender, genius, estúdio, criar, playground
  learn/ genius/ studio/   regras e conteúdo de cada modo
  hands/         rastreamento das mãos pela câmera
  theory/        escalas, acordes e assistência de notas
  ui/ render/ light/       interface, desenho e iluminação
tests/unit/      testes unitários
docs/            arquitetura, formato de música e testes
legacy/          a versão original, em um único arquivo
```

Mais detalhes: [arquitetura](docs/ARCHITECTURE.md), [formato de música](docs/SONG_FORMAT.md) e [testes](docs/TESTING.md).

### Publicação

O Netlify lê o [`netlify.toml`](netlify.toml): instala, roda os testes, gera o build e publica a pasta `dist`.

## Status

Em uso e no ar. Os testes unitários cobrem teoria musical, síntese, tempo, prática e o jogo da memória. O comportamento em aparelhos reais (latência, vibração, câmera com mãos de verdade) ainda depende de teste manual; o roteiro está em [docs/TESTING.md](docs/TESTING.md).

Este repositório ainda não tem licença, então valem as regras padrão de direitos autorais.
