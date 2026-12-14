# BTM · Beyond the Machine · Moodboard

**Organic Intelligence. Technical Precision. Human Sensibility.**

Moodboard 3D e infinito das referências visuais do projeto. Fundo branco, peças espalhadas por igual em todas as direções, com desfoque de profundidade, tudo sem som.

## Navegação

| Ação | Desktop | Celular |
|---|---|---|
| Avançar / recuar | scroll, ↑ ↓ ou W S | arrastar na vertical |
| Mover para os lados / cima / baixo | arrastar, ← → A D, Q E | arrastar na horizontal |
| Zoom | ctrl + scroll, pinça no trackpad, + − | pinça |
| Abrir uma peça | clique ou Enter | toque |
| Voltar | Esc ou clique no vazio | toque no vazio |
| Inclinar o aparelho | não se aplica | botão "sensor" (pede permissão no iPhone) |
| Peça aleatória | botão "descobrir" ou R | botão "descobrir" |
| Voltar ao início | 0 | não se aplica |

Depois de alguns segundos parado, a câmera entra em **deriva** e passeia sozinha. Dá pra desligar no botão "deriva".

No celular, o botão **sensor** usa o giroscópio: inclinar o aparelho faz a câmera olhar e deslizar para aquele lado. Funciona no GitHub Pages; dentro da prévia do Claude o navegador bloqueia o sensor.

## Estrutura

```
index.html   a página (sem dependências, só Google Fonts)
refs.json    a lista de keywords e de referências
media/       imagens (.webp), vídeos (.mp4 sem áudio) e capas dos vídeos (.jpg)
```

## Como adicionar uma referência

1. Coloque o arquivo em `media/`. Imagens: de preferência `.webp` ou `.jpg` com até ~1400 px. Vídeos: `.mp4` H.264 sem áudio, até ~8 MB.
2. Acrescente uma linha em `refs.json`, dentro de `"refs"`:

```json
{"id":"REF.038","type":"image","src":"media/minha-ref.webp","w":1080,"h":1350,"keys":["Organic Computing","Information Aesthetics"]}
```

- A **primeira** keyword aparece na legenda da peça. Todas servem pro filtro.
- A posição de cada peça no espaço é calculada automaticamente: elas se espalham por igual num volume que se repete em todas as direções.
- `w` e `h` são as dimensões do arquivo (só a proporção importa).
- Vídeo: use `"type":"video"` e acrescente `"poster":"media/capa.jpg"`.
- Opcionais: `"credit":"@autor"` e `"series":"nome da série"`.

No celular a página usa uma versão mais leve de cada vídeo, com o mesmo nome terminado em `-m` (ex.: `media/minha-ref-m.mp4`), e toca no máximo 2 ao mesmo tempo. Se essa versão não existir, gere com o segundo comando abaixo.

Para comprimir um vídeo e tirar o áudio:

```
ffmpeg -i entrada.mp4 -an -vf "scale='min(720,iw)':-2" -c:v libx264 -crf 28 -preset veryfast -movflags +faststart media/saida.mp4
```

Versão leve para celular:

```
ffmpeg -i media/saida.mp4 -an -vf "scale='min(480,iw)':-2,fps=24" -c:v libx264 -profile:v main -crf 30 -preset veryfast -movflags +faststart media/saida-m.mp4
```

## Publicar no GitHub Pages

Settings → Pages → Branch `main`, pasta `/` (ou `/docs`, se estiver lá). A página precisa ser aberta por um servidor: abrindo o `index.html` direto do computador, o `refs.json` não carrega. Para testar localmente: `python3 -m http.server` dentro da pasta e acesse `localhost:8000`.

## Créditos

As referências foram coletadas no Pinterest e pertencem aos seus autores. Créditos conhecidos estão no campo `credit` de cada peça.
