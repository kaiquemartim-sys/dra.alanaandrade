# Mini site – Dra. Alana Andrade (link da bio)

Página estática (só HTML e CSS, sem JavaScript) em que **a página inteira é o flyer**.
Por cima da imagem ficam áreas clicáveis invisíveis (`.hit`) e um pequeno ícone do Instagram:

| Área | Onde fica no flyer | Para onde leva |
|---|---|---|
| `.hit--instagram` | Logo + nome da Dra. Alana | Instagram |
| `.hit--icon` | Ícone do Instagram (visível) logo abaixo do botão verde | Instagram |
| `.hit--whatsapp` | Botão verde "Agende sua experiência pelo WhatsApp" | WhatsApp com mensagem pronta |

```
dra-alana-andrade/
  index.html
  css/style.css
  assets/img/flyer.jpg   (flyer, 941 x 1671 px)
  assets/img/logo.png    (favicon gerado do logo)
  README.md
```

## 1. Links já configurados

- **WhatsApp:** `https://wa.me/5581994952668?text=...` (+55 81 99495-2668), com a mensagem pronta *"Olá! Vim pelo seu Instagram e gostaria de agendar um horário."*
  Para mudar a mensagem, edite o texto depois de `?text=` (codificado em URL: espaço = `%20`, `á` = `%C3%A1`, `!` = `%21`).
- **Instagram:** `https://www.instagram.com/draalanaanddrade/` (perfil). Vale para o logo/nome e para o ícone abaixo do botão do WhatsApp.
  Para trocar, altere o `href` das duas âncoras `.hit--instagram` e `.hit--icon` no `index.html`.

## 2. Ver no computador

- **Mais simples:** dê dois cliques em `index.html` e ele abre no navegador.
- **Com servidor local** (opcional), dentro da pasta do projeto:
  ```
  python3 -m http.server 8000
  ```
  e abra http://localhost:8000
- Para ver como no celular: no navegador aperte `F12` e ative o modo dispositivo (ícone de celular).

## 3. Publicar no GitHub Pages (grátis)

1. Crie um repositório no GitHub (ex.: `dra-alana-andrade`) e envie **o conteúdo da pasta** (o `index.html` precisa ficar na raiz do repositório).
2. No repositório: **Settings → Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)` e salve.
4. Em ~1 minuto o site fica em `https://SEU-USUARIO.github.io/dra-alana-andrade/`.
5. Cole esse endereço no campo **Site** do perfil do Instagram.

## 4. Publicar na Vercel (grátis)

**Pelo site:**
1. Entre em https://vercel.com e faça login (pode ser com o GitHub).
2. **Add New → Project** e importe o repositório do GitHub.
3. Em *Framework Preset* deixe **Other**; não precisa de build command nem output directory. Clique em **Deploy**.

**Pelo terminal:**
```
npm i -g vercel
cd dra-alana-andrade
vercel --prod
```
Você recebe um endereço `https://nome-do-projeto.vercel.app` (dá para ligar um domínio próprio em *Settings → Domains*).

## 5. Editar links e posição das áreas

**Links:** abra `index.html` e altere o `href` de cada `<a class="hit ...">`.

**Posição/tamanho das áreas:** em `css/style.css`, bloco `.hit--instagram` e `.hit--whatsapp`.
Os valores são **porcentagem da imagem** (flyer de **941 x 1671 px**):

```
left   = x do canto esquerdo  / 941  × 100
top    = y do topo            / 1671 × 100
width  = largura em px        / 941  × 100
height = altura em px         / 1671 × 100
```

Valores atuais (em px do flyer original):

| Área | x | y | largura | altura |
|---|---|---|---|---|
| Instagram | 66 | 46 | 383 | 368 |
| WhatsApp | 94 | 1432 | 755 | 126 |
| Ícone Instagram | 438 | 1583 | 66 | 66 |

**Para enxergar as áreas enquanto ajusta**, acrescente temporariamente no CSS:
```css
.hit { background: rgba(255, 0, 0, .3); }
```
Remova depois de ajustar.

**Trocar o flyer:** substitua `assets/img/flyer.jpg`. Se o novo flyer tiver outro tamanho, atualize `width` e `height` da `<img>` no `index.html`, o `1671 / 941` no `--page-h` e o `url(...)`/proporção em `style.css`, e refaça as porcentagens.

**Adicionar outro botão:** copie um `<a class="hit hit--novo" ...>` no `index.html` e crie `.hit--novo { left:…; top:…; width:…; height:…; }` no CSS.

## Detalhes técnicos

- Largura máxima de 560 px, centralizado, fundo preto.
- Em telas mais altas que 9:16, o espaço que sobra é preenchido com as bordas do próprio flyer (espelhadas, desfocadas e com degradê), sem barras pretas.
- Respeita a área segura do iPhone (`env(safe-area-inset-top/bottom)`).
- Acessibilidade: `alt` descreve todo o texto do flyer, cada link tem `aria-label` e o foco por teclado (`:focus-visible`) mostra contorno dourado.
