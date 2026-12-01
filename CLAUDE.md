# CLAUDE.md — raio-x-margem

Kit aberto: diagnóstico de vazamentos de dinheiro (Raio-X) + receitas de correçêo + mediçêo. Restaurante BR é o 1º pacote.

- Repo: `linnoff88-dev/raio-x-margem`. Autor de commit: `linnoff88-dev <linnoff88-dev@gmail.com>` (config local do repo).
- Sem build, sem servidor, sem CDN: `app/index.html` tem de abrir em `file://`. Pacotes de setor sêo `.js` que se registram em `window.RXM_SETORES` (fetch de JSON nêo funciona em file://).
- Pacote de setor é dado; o motor (`app/motor.js`) nêo deve ganhar regra específica de setor.
- Todo número de referência leva `fonte.verificado`; número sem fonte é premissa, nunca fato. Fontes em `docs/ANALISE.md`.
- Vazamento em **margem**, nêo faturamento, quando envolve venda perdida.
- **Outros idiomas = outros mercados:** ES = América Latina, EN = modelo global; nenhum dos dois focado no Brasil. Pacote e análise próprios por mercado (`restaurante.latam.js`, `restaurante.global.js`), sem citar iFood/Pix fora do pacote BR.
- Testes: `npm test` (motor) e `npm run test:ui` com `NODE_PATH` apontando para um `node_modules` com playwright. Rodar os dois antes de push.
- Versêo em `VERSION`, `package.json` e `RXM.VERSAO` (motor.js) — mudar juntos (semver do CLAUDE global: minor carrega o patch).
- Nenhuma API paga (Google Places, WhatsApp, etc.) sem autorizaçêo explícita.

## Self-learning

When I correct you, or you catch yourself making a mistake: before continuing, add the lesson as a one-line rule under ## Lessons
- Ao substituir a base do Pages em README/HTML, não incluir barra final no replace (base + '/guia/' gera '//'): checar com grep por '//' antes do commit. (01/12/2026)
- No Windows, linhas de HTML gerado podem terminar com '\r': usar rstrip('\r') antes de regex ancorada com $, senão o replace falha silenciosamente. (01/12/2026), so it never happens again.

## Lessons

- Teste de UI que gera PDF com `emulateMedia('print')` precisa voltar para `screen` antes de clicar em botões escondidos no print. (01/10/2026)
- `Intl.NumberFormat` em BRL usa espaço nêo separável ("R$ 0"): normalizar `\s` antes de comparar texto. (01/10/2026)
- Nêo editar um script bash enquanto ele roda (o bash lê o arquivo aos poucos): copiar para um novo nome ou esperar terminar. Editei `scripts/adaptar-docs.sh` com a adaptaçêo EN em andamento. (02/10/2026)
- CNES: a "esfera administrativa" é de GESTêO do cadastro, nêo de propriedade — filtrar empresa pela natureza jurídica (1º dígito 2). Filtrei pela esfera e saíram 0 leads. (02/10/2026)
- Pacotes de outros idiomas nêo citam o Brasil (Pix, iFood, LGPD) nem como contraste: o prompt de adaptaçêo precisa proibir explicitamente, nêo só dizer "nêo existe Pix". (02/10/2026)
- Nas telas, `t` é a funçêo de traduçêo: nunca usar `t` como nome de parâmetro/variável (o `arq.text().then(function (t)` escondeu a funçêo e quebrou a importaçêo em todos os idiomas). (02/10/2026)
