# Página de links — Carol Nunes · Beauty Artist

Mini landing page boutique que substitui o Linktree. Arquivo único, sem login,
sem build. Abre direto: `contato/index.html`.

Estética: editorial, atemporal, feminina — alinhada ao guia de marca
(monograma CN, Cormorant Garamond, DM Sans, paleta café/dourado/creme).

---

## ✏️ Como editar (tudo num lugar só)

Abra `contato/index.html`, ache o bloco **`const CONFIG = {`** no `<script>`.

| O que mudar | Onde |
|-------------|------|
| Nome / kicker / descrição | `CONFIG.name`, `CONFIG.kicker`, `CONFIG.tagline` |
| **Número do WhatsApp** | `CONFIG.whatsapp` — DDI+DDD, só números (ex.: `5511987654321`) |
| Instagram / TikTok | `CONFIG.instagram`, `CONFIG.tiktok` |
| Cidade / atendimento | `CONFIG.location` |
| Enquadramento da foto | `CONFIG.photoPosition` (ex.: `'center 10%'` sobe o rosto) |

## 📸 Foto de perfil — modo de ajuste

Abra a página com **`?edit`** no fim da URL (ex.: `makecarolnunes.com.br/contato/?edit`).
Aparece um editor onde você pode:

- **Enviar uma foto** (testa quantas quiser),
- **arrastar** a foto dentro do quadro para reposicionar,
- dar **zoom**,
- **Salvar** o enquadramento (fica guardado no seu aparelho para você comparar).

> O ajuste salvo vale só no SEU navegador (é para testar). Quando achar a foto
> e o enquadramento ideais, me envie a foto escolhida que eu fixo no site para
> todas as visitantes (vira o `perfil.jpg` definitivo + posição padrão no CONFIG).

Foto padrão atual: **CAROL-634** do seu ensaio (`perfil.jpg`).

## 🅰️ Fontes da marca

- **Cormorant Garamond** (nome/títulos) e **DM Sans** (texto/UI) → já carregam do Google Fonts.
- **Títulos dos botões:** DM Sans em **versais** (maiúsculas espaçadas). Dá para
  testar outras no painel ✎ → "Fonte dos botões"; me peça para fixar se mudar.
- **Eyesome Script** (assinatura no rodapé) é fonte paga e **não** está no Google.
  Para ela aparecer também para as visitantes, coloque o arquivo em
  `contato/fonts/eyesome.woff2`. Sem o arquivo, a assinatura cai elegantemente
  no Cormorant itálico (continua bonita).

## 🎨 Paleta (oficial)

`#2C1A0E` ébano · `#4A2E1A` café · `#B8975A` dourado · `#F5EDE3` creme.

## ➕ Adicionar um link novo

No bloco **`const LINKS = [`**, copie um item e cole no fim:

```js
{
  id:'meu-link',          // identificador único (para o analytics)
  variant:'default',      // primary | default | soon
  title:'Título do botão',
  sub:'Descrição curta',  // opcional — omita para botão só com título
  href:'https://...',     // ou  WA()  para abrir o WhatsApp
},
```

Para **lançar o curso**: no item `cursos`, troque `variant:'soon'` → `'default'`,
remova o `badge:'Em breve'` e preencha o `href`.

Os botões de WhatsApp (`WA()`) abrem a conversa **sem mensagem pronta** — a
cliente escreve o que quiser.

## 📊 Analytics (cliques)

- **Local (já funciona):** abra a página com `?stats` no fim da URL
  → painel com a contagem de cliques de cada botão neste aparelho.
- **Relatórios completos:** crie uma conta no Google Analytics, pegue o ID
  `G-XXXXXXX` e cole em `CONFIG.gaId`. Cada clique vira o evento `link_click`.

## 🌐 Endereço e hospedagem

- **Link da bio:** `makecarolnunes.com.br/contato`
- `makecarolnunes.com.br` (raiz) e qualquer endereço inexistente levam para `/contato/`.
- Hospedado no **GitHub Pages** (repositório `makecarolnunes/site`, público). Grátis, sem créditos.
- O arquivo `CNAME` guarda o domínio — não apague.

### Atualizar a página
Edite os arquivos e faça `git push`. Ou, pelo navegador: no GitHub, abra o
arquivo → ✏️ editar (ou **Add file → Upload files** para trocar a foto) → **Commit**.
Sai no ar em ~1 minuto.

### DNS (Registro.br → makecarolnunes.com.br → DNS → Editar zona)
| Tipo | Nome | Valor |
|------|------|-------|
| A | (vazio) | 185.199.108.153 |
| A | (vazio) | 185.199.109.153 |
| A | (vazio) | 185.199.110.153 |
| A | (vazio) | 185.199.111.153 |
| CNAME | www | makecarolnunes.github.io |

O antigo `makecarolnunes.netlify.app` redireciona para cá (pasta `links/` do
repositório `meu-studio`, publicada no Netlify).
