# LP 4 — Pads e Leitores Móveis · Smartx

Landing page de **leitores, coletores e pads RFID UHF** da Smartx.
Destino da campanha de Google Ads **02 "Pads e Leitores Móveis Smartx"**, grupo **Pads, Leitores e Coletores RFID** (SP, MG, SC e PR; atendimento em todo o Brasil).
Palavra-chave principal: **leitor rfid** (está no H1 e no título da aba).

URL final: `https://lp.smartx.com.br/leitores-rfid` (canonical, sitemap e robots já apontam para ela; o `vercel.json` serve a página nesse caminho e na raiz).

## Estrutura

`index.html`: página única e autocontida (HTML, CSS e JS inline). Sem dependência externa: a fonte Plus Jakarta Sans vai em `assets/fonts/`. Sem menu de navegação, sem botão de WhatsApp e sem formulário próprio. Header, slots de shortcode, CTAs e rodapé seguem o padrão B2 (LP-STARTER-B2 v2.8).

Seções: topo (H1 + selos; coletor com fundo transparente e ondas RFID em SVG; 3 modelos) · números e logos de clientes (carrossel) · equipamentos (4 linhas com os 8 modelos) · tabela "qual leitor usar" (8) · frase de autoridade + custos da contagem manual · aplicações (4) · como funciona (4 passos) + dados que o cliente pode enviar (6) · segmentos (8) · diferenciais (5) · perguntas frequentes (9, com FAQPage no JSON-LD) · faixa de CTA · cotação.


## Desempenho (17/12/2026)

- Fonte **Plus Jakarta Sans** servida com a página (`assets/fonts/`, variável 400–800, latin e latin-ext; licença OFL), com `preload` e `@font-face` no início do `<style>`. Antes vinha do Google Fonts e bloqueava a renderização (~0,8 s).
- O topo não usa mais a animação de entrada: o H1 é o LCP e só aparecia depois do JavaScript. No Lighthouse mobile local (LP 3), FCP foi de 3,0 s para 1,3 s e LCP de 3,1 s para 2,0 s.
- Logo do header em `logo-smartx-preto-400.webp` (400×64); o original de 744px segue no JSON-LD.
- No WordPress (`lps.187-127-0-159.sslip.io`) o desempenho fica no vermelho por causa do servidor e dos plugins, não da página: Apache sem gzip/brotli e em HTTP/1.1, jQuery e `b2-suite/chat.js` no `<head>` sem `defer`, e GTM + 2 gtag + pixel da Meta carregados de imediato.

## Oferta (8 itens em 4 grupos)

| Grupo | Modelos | Imagem |
|---|---|---|
| Pad de mesa | X Pad | `assets/leitores/x-pad.webp` |
| Leitores de mão | Leitor RFID UHF Raquete · X1128 Sled · XR6 Sled | `raquete-rfid-uhf.webp`, `x1128-sled.webp`, `xr6-sled.webp` |
| Coletores com Android | XR2 · XC72 | `xr2.webp`, `xc72.webp` |
| Grandes áreas | Read Car · Pallet Reader | `read-car.webp`, `pallet-reader.webp` |

Nomes dos anúncios: X Pad = Leitor de Mesa Pad UHF · Read Car = Hunter Car · Pallet Reader = Leitor Pallet. Fotos tiradas do site smartx.com.br e recortadas em 800×800 com fundo branco.

## Topo (revisão de 17/12/2026)

- Foto principal: **XC72** (antes era o X1128). Como a antena do XC72 fica à direita, as ondas RFID em SVG foram espelhadas para esse lado e a sombra foi levada para baixo do cabo (bloco "Topo com o XC72" no fim do CSS).
- Atalhos de modelo: X Pad · **XR6 Sled** (no lugar da Raquete) · **X1128 Sled** (no lugar do XC72, que virou a foto principal). Fotos do XR6 e do XC72 tiradas do site em 1400px.
- A Raquete continua nos cards de equipamentos e na tabela; saiu só do topo.

## Clientes em destaque e FAQ (revisão de 17/12/2026, LPs 2, 3, 4 e 5)

- **Riachuelo, Renner e Havan** ficam numa fileira fixa de 3 cartões maiores (`.logos-featured`), logo abaixo de "Empresas que confiam na Smartx" e antes do carrossel, que segue com os demais logos. A altura de cada logo é ajustada por `--h` no próprio `<img>` para os três terem o mesmo peso visual. No celular, os 3 cartões ficam um embaixo do outro. CSS no bloco "Clientes em destaque" no fim do `<style>`.
- **"O que é RFID?"** é a primeira pergunta do FAQ, também no FAQPage do JSON-LD.

## Padrão B2 (igual nas 5 LPs da Smartx)

- **Header** no modelo da Safemine: barra branca fixa, filete âmbar→grafite no topo, logo preto, frase central com selo (some abaixo de 1024px) e CTA retangular "Solicite sua cotação" ("Cotação" no celular). Sombra só depois de rolar. Sem menu.
- **Largura do conteúdo**: 1320px, com margens de 24px no celular e 40px no desktop (`--page` e `--gutter` no fim do CSS). Header, seções e rodapé usam a mesma largura.
- **CTAs** iguais nas 5: cantos de 12px, âmbar `#f5a40c` com texto grafite, ícone de 18px. Tamanhos: hero 56px (fonte 16px) · seções 52px (15px) · cards 44px (14px, branco com borda) · linha de tabela 36px (13px). Faixa âmbar usa o botão grafite. Bloco "CTAs" no fim do CSS (`--cta-*`).
- **Tipografia** igual nas 5: Plus Jakarta Sans; H1 56px · H2 44px · H3 de card 20px, de linha de produto 25px, de painel 32px · texto 16px · texto de apoio 17px · eyebrow 12px (15px no hero). Bloco "Tipografia" no fim do CSS.
- **Logo** do header leva a https://www.smartx.com.br/ (nova aba).
- **Rodapé** em uma linha a partir de 1300px (entre 1024 e 1299px quebra centralizado): © ano automático + link smartx.com.br · endereço · telefone (11) 5034-8111 e e-mail smartx@smartx.com.br (os do site, página Contato) · política de privacidade · "Desenvolvido por B2 Marketing Industrial".
- **CNPJ pendente**: não está no site da Smartx; entra no primeiro item do rodapé quando o cliente enviar.

## Direção visual (revisão de 30/11/2026, igual nas 5 LPs)

- **Hero** de ponta a ponta, colado no header, cantos arredondados só embaixo; 3 colunas (texto · visual · chat de 300px) com o texto mais largo; cabe na dobra de 900px.
- **Seções** em faixas retas (sem cartão), respiro de 96px (64px no celular), fundo alternado branco/cinza `#f5f5f3` entre as claras; cabeçalhos à esquerda.
- **Ordem** "produto primeiro": prova → linhas → tabela → dor → aplicações → como funciona → segmentos → diferenciais → faixa âmbar → FAQ → cotação.
- **Prova**: números soltos com divisórias + logos em cartões num carrossel. **Diferenciais**: título, texto e CTA à esquerda; cartão escuro "Fabricação própria" + 2×2.
- **Cotação** no padrão B2 4.1.4: fundo cinza, formulário à esquerda, texto + 3 selos à direita (no celular o texto vem antes).
- Ícones (44px, grafite com ícone âmbar), FAQ (860px, "+"/"−") e cartões claros (canto 16px) iguais nas 5.
- O bloco "DIREÇÃO VISUAL" fica no fim do CSS.

## Conversão (2 shortcodes + CTAs do plugin)

- **Chat**: coluna de 300px no hero, `<div id="shortcode-chat">[atendimento_chat id="default"]</div>`.
- **Formulário**: seção de cotação, `<div id="shortcode-cotacao">[atendimento_form id="default-form"]</div>`.
- Os dois espaços não têm caixa, título nem placeholder: só o shortcode, que o WordPress renderiza ao publicar.
- Todo CTA de conversão é `<button type="button" class="btn-slave-whats">`: o plugin de atendimento captura o clique.
- Sem WhatsApp (decisão do cliente) e sem barra fixa de CTA no celular.

## Rastreamento (`data-cta`, para configurar no GTM/GA4)

`header-cta` · `hero-primary` · `hero-secondary` · `hero-modelo-xpad` · `hero-modelo-xr6` · `hero-modelo-x1128` · `linhas-xpad` · `linhas-leitores-mao` · `linhas-coletores` · `linhas-grandes-areas` · `especificacoes-cta` · `processo-cta` · `faixa-cta` · `cotacao-cta` (botão "Falar com especialista" da cotação)

## Configuração (bloco `CONFIG` no `<script>` final)

- `gtmId`: ID do Google Tag Manager. Vazio = não carrega.
- `privacyUrl`: política de privacidade (já com a do site).
- Eventos no `dataLayer`: `cta_click` (com `cta_local` = `data-cta` e `produto`) e `faq_open`.

## Cores

Tokens **provisórios** (grafite + âmbar do "X" do logo) no `:root`, iguais aos das LPs 1 e 2. Quando a Smartx enviar os hex oficiais, troque só ali.

## Imagens pendentes

| Arquivo | Onde | Situação |
|---|---|---|
| `aplicacao-inventario-estoque.webp`, `aplicacao-inventario-patrimonial.webp`, `aplicacao-localizacao.webp`, `aplicacao-gravacao.webp` (1200×900) | cards de aplicação | **pendentes** — entram sozinhas quando o arquivo existir em `assets/`; suba as 4 juntas para os cards ficarem iguais |
| Topo | `hero-xc72-transparente.webp` e `leitores/*-transparente.webp` | fotos do site com o fundo branco removido (para o fundo escuro do topo) |

## Pendências

- ID do GTM. Conferir no WordPress os shortcodes do chat e do formulário (hoje com os ids padrão `default` e `default-form`).
- Hex oficiais de cor.
- Fotos de aplicação (4).
- **Confirmar com o cliente:** a foto do XR2 mostra a marca HID e a tela do XC72 mostra "Chainway", o que contradiz o selo "fabricação própria" (fotos vindas do próprio site da Smartx).
- Lacunas do briefing sem resposta na página: "leitor rfid longo alcance" (sem ficha técnica), comunicação dos coletores, prazo de entrega e suporte.

## Deploy

- **Vercel** (projeto `lp-4-pads-e-leitores-moveis`), conectada a este repositório: todo push na `main` publica em produção.
- **WordPress (branch `wp-build`)**: todo push na `main` roda o workflow `.github/workflows/build-wp.yml`, que executa `scripts/build-wp.py` e publica a saída na branch órfã `wp-build`, lida pelo plugin B2 LP Publisher. A saída tem o `index.html` na raiz, só os arquivos de `assets/` que a página usa, com caminhos absolutos (`/assets/...`), e `robots.txt` e `sitemap.xml`. O script falha se faltar algum arquivo referenciado, exceto as fotos de aplicação (`data-img`), que são opcionais: enquanto não existirem, só geram aviso; quando forem enviadas, entram no próximo build.
- Para conferir localmente: `python3 scripts/build-wp.py` gera `dist/` (fora do Git) e lista as imagens opcionais pendentes e os arquivos de `assets/` sem uso na página.
