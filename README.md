# LP 4 — Pads e Leitores Móveis · Smartx

Landing page de **leitores, coletores e pads RFID UHF** da Smartx.
Destino da campanha de Google Ads **02 "Pads e Leitores Móveis Smartx"**, grupo **Pads, Leitores e Coletores RFID** (SP, MG, SC e PR; atendimento em todo o Brasil).
Palavra-chave principal: **leitor rfid** (está no H1 e no título da aba).

URL final: `https://lp.smartx.com.br/leitores-rfid` (canonical, sitemap e robots já apontam para ela; o `vercel.json` serve a página nesse caminho e na raiz).

## Estrutura

`index.html`: página única e autocontida (HTML, CSS e JS inline). Única dependência externa: Google Fonts (Plus Jakarta Sans). Sem menu de navegação, sem botão de WhatsApp e sem formulário próprio.

Seções: topo (H1 + selos; coletor com fundo transparente e ondas RFID em SVG; 3 modelos) · números e logos de clientes (carrossel) · equipamentos (4 linhas com os 8 modelos) · tabela "qual leitor usar" (8) · frase de autoridade + custos da contagem manual · aplicações (4) · como funciona (4 passos) + dados que o cliente pode enviar (6) · segmentos (8) · diferenciais (5) · perguntas frequentes (8, com FAQPage no JSON-LD) · faixa de CTA · cotação.

## Oferta (8 itens em 4 grupos)

| Grupo | Modelos | Imagem |
|---|---|---|
| Pad de mesa | X Pad | `assets/leitores/x-pad.webp` |
| Leitores de mão | Leitor RFID UHF Raquete · X1128 Sled · XR6 Sled | `raquete-rfid-uhf.webp`, `x1128-sled.webp`, `xr6-sled.webp` |
| Coletores com Android | XR2 · XC72 | `xr2.webp`, `xc72.webp` |
| Grandes áreas | Read Car · Pallet Reader | `read-car.webp`, `pallet-reader.webp` |

Nomes dos anúncios: X Pad = Leitor de Mesa Pad UHF · Read Car = Hunter Car · Pallet Reader = Leitor Pallet. Fotos tiradas do site smartx.com.br e recortadas em 800×800 com fundo branco.

## Conversão (shortcode do plugin)

Na seção `#cotacao` há o `<div id="shortcode-cotacao">`. Cole ali o shortcode do plugin (ou o HTML que ele gera).
Enquanto o div estiver vazio, aparece um **bloco provisório** que abre um e-mail para `smartx@smartx.com.br` já com os 6 dados da cotação, o equipamento clicado e as UTMs/gclid. Para trocar o e-mail, edite `CONFIG.fallbackEmail`.

## Configuração (bloco `CONFIG` no fim do `index.html`)

- `gtmId`: ID do Google Tag Manager. Vazio = não carrega.
- `privacyUrl`: política de privacidade (já com a do site).
- Eventos no `dataLayer`: `cta_click` (com `cta_local` e `produto`) e `faq_open`. UTMs, `gclid` e `keyword` ficam guardados por 90 dias.

## Cores

Tokens **provisórios** (grafite + âmbar do "X" do logo) no `:root`, iguais aos das LPs 1 e 2. Quando a Smartx enviar os hex oficiais, troque só ali.

## Imagens pendentes

| Arquivo | Onde | Situação |
|---|---|---|
| `aplicacao-inventario-estoque.webp`, `aplicacao-inventario-patrimonial.webp`, `aplicacao-localizacao.webp`, `aplicacao-gravacao.webp` (1200×900) | cards de aplicação | **pendentes** — entram sozinhas quando o arquivo existir em `assets/`; suba as 4 juntas para os cards ficarem iguais |
| Topo | `hero-coletor-rfid-transparente.webp` e `leitores/*-transparente.webp` | fotos do site com o fundo branco removido (para o fundo escuro do topo) |

## Pendências

- Shortcode do plugin e GTM.
- Hex oficiais de cor.
- Fotos de aplicação (4).
- **Confirmar com o cliente:** a foto do XR2 mostra a marca HID e a tela do XC72 mostra "Chainway", o que contradiz o selo "fabricação própria" (fotos vindas do próprio site da Smartx).
- Lacunas do briefing sem resposta na página: "leitor rfid longo alcance" (sem ficha técnica), comunicação dos coletores, prazo de entrega e suporte.

## Deploy

Vercel (projeto `lp-4-pads-e-leitores-moveis`), conectada a este repositório: todo push na `main` publica em produção.
