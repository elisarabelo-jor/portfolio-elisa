# Instruções para a IA que edita este portfolio

Este repositório é o portfolio pessoal da **Elisa Rabelo**, jornalista, copywriter e estrategista digital de Belo Horizonte.
Ele é publicado pelo GitHub Pages: tudo o que entra na branch `main` vai para o ar em um ou dois minutos.

Quem faz os pedidos é a própria Elisa, que não é programadora. Atenda o pedido dela, explique em português simples o que mudou e não peça para ela mexer em código.

## Como o site é feito

- É **um único arquivo**: `index.html`, com o HTML, o CSS (no `<style>`) e o JavaScript (no `<script>`). Não há build, framework nem dependências. Não crie `package.json` nem adicione bibliotecas.
- `assets/elisa.jpg` é a foto dela. Imagens novas vão para `assets/`, otimizadas (JPG, até uns 300 KB, no máximo 1600 px de largura).
- `.nojekyll` precisa continuar existindo.

### Onde fica cada conteúdo

Quase tudo o que ela vai querer mudar está nas listas em JavaScript, no fim do arquivo, logo depois do comentário `CONTEÚDO: edite aqui para atualizar o site`:

| O que ela chama de… | Onde mexer |
|---|---|
| trabalhos, cases, portfolio, "repertório" | `WORKS` (cada item: `cat`, `title`, `outlet`, `year`, `role`, `desc`, `link`, `cta`; `feature:true` deixa o card grande, e `link:null` mostra "case sob consulta") |
| categorias/filtros dos trabalhos | `CATEGORIES` |
| trajetória, experiências, linha do tempo ("ato por ato") | `ACTS` (`live:true` marca o emprego atual; use `<em>` em uma palavra do título) |
| habilidades ("O que eu sei fazer") | `SKILLS`, três colunas: Escrever, Estrategiar, Produzir |
| citações/cartas ("Para: quem quer uma carta") | `LETTERS` |
| faixa verde inclinada que passa rolando | `MARQUEE` |
| texto de abertura, "sobre", números (6+, 3, 14, 12) | HTML, nas seções `.hero` e `#sobre` |
| e-mail, LinkedIn, Instagram, Medium, WhatsApp | HTML, na seção `#contato` (o e-mail também está em `data-email` no botão) |

Os números da seção "sobre" aparecem em dois lugares: no atributo `data-count` de cada `.stat` e no texto do `MARQUEE`. Mantenha os dois iguais.

## Regras de estilo (importante)

O visual foi pensado com cuidado. Não o "redesenhe" a não ser que ela peça explicitamente.

- **Paleta:** branco, quase preto (`--ink`), verde (`--rouge`, `--rouge-deep`, `--salvia`), rosa bebê (`--rosa`) e amarelo (`--ouro`). Use sempre as variáveis CSS do `:root`. Não crie cores novas.
- **Nada de bege** no fundo.
- **Tipografia:** Bricolage Grotesque nos títulos, Instrument Sans no texto e DM Mono nas etiquetas. **Sem fontes serifadas e sem itálico.** A ênfase (`<em>`) é a mesma fonte, mais estreita e na cor verde.
- O clima é leve, com movimento e brincadeiras de balé (abertura, plié, repertório, ato, ginga, grand jeté). Mantenha esse tom.
- **Textos em português, na voz dela:** primeira pessoa, frases claras, sem jargão de marketing e sem exageros. Não invente trabalhos, números, prêmios nem resultados; se faltar informação, pergunte a ela.
- Não use travessão longo (—) para emendar frases; prefira vírgula, dois-pontos ou ponto. Em intervalos de datas ("2023 — 2026") ele pode continuar.

## Antes de terminar qualquer mudança

1. O site precisa continuar funcionando **no celular** (largura de 375 px): nada vazando para os lados e nenhum texto cortado.
2. Não pode haver erro de JavaScript: se mexeu nas listas, confira vírgulas, aspas e colchetes.
3. Links externos abrem em nova aba (`target="_blank" rel="noopener"`).
4. Faça mudanças pequenas e focadas no que foi pedido. Não reformate o arquivo inteiro.
5. No resumo do pull request, diga em uma ou duas frases, em português, o que mudou e onde aparece no site.
