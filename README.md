# Raio-X de Margem

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

[![Raio-X de Margem](guia/assets/banner.jpg)](https://inematds.github.io/raio-x-margem/guia/)

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/raio-x-margem/guia/** Â· App online: **https://inematds.github.io/raio-x-margem/app/**

ðŸŽ¬ VÃ­deo: https://www.youtube.com/watch?v=CtEveoP1r0s

**Kit aberto para encontrar onde um negÃ³cio perde dinheiro, mostrar em reais, corrigir e provar o que voltou.**
Setores: **restaurante, hotel/pousada, clÃ­nica, salÃ£o** (e o modelo genÃ©rico "serviÃ§os com agenda"), em trÃªs mercados: **Brasil (PT), AmÃ©rica Latina (ES) e global (EN)**.

> NÃ£o vende IA. NÃ£o vende aplicativo. Vende **menos perda, mais margem, mais controle e mais recorrÃªncia.**

## Achar o cliente: CaÃ§ador de Margem

`coletor/` monta a lista de restaurantes de um bairro com **fontes abertas** (CNPJ da Receita + OpenStreetMap + site do prÃ³prio restaurante, IA pela assinatura opcional) e `app/cacador.html` pontua, estima o potencial, gera a abordagem e acompanha cada lead atÃ© o Raio-X. Passo a passo em [`coletor/README.md`](coletor/README.md).

## Coletar leads (em massa) e os limites

Um formulÃ¡rio ou um comando por bairro e setor â€” lista com fontes abertas, junta, prioriza por nome de fachada e enriquece:

```bash
python3 coletor/servidor.py          # tela em http://127.0.0.1:8790/app/coletar.html
bash coletor/rodar.sh --setor restaurante --uf PR --cidade Curitiba --bairro Batel --limite 30 --ia claude
```

**Daria para raspar Google Maps, Instagram, apps de delivery e sites de reserva â€” o kit nÃ£o raspa**, porque os termos proÃ­bem e o risco cai em vocÃª e no cliente. Para cada fonte hÃ¡ um caminho alternativo (dado do dono, cadastro oficial, sinal indireto, API oficial, conferÃªncia assistida): **[docs/FONTES-E-LIMITES.md](docs/FONTES-E-LIMITES.md)** Â· no guia: [Fontes e limites](https://inematds.github.io/raio-x-margem/guia/#fontes).

## Como usar num cliente (6 passos)

1. **Abra `app/index.html`** no navegador (duplo clique; funciona offline, sem instalar nada).
2. **Preencha com o dono**, com extrato do marketplace e da maquininha abertos. Campo que ele nÃ£o sabe fica vazio.
3. **Imprima o relatÃ³rio** (botÃ£o *Imprimir relatÃ³rio / PDF*) e **salve o diagnÃ³stico** (.json) â€” essa Ã© a base "antes".
4. **Abra a receita** do vazamento de maior prioridade em [`docs/modulos/`](docs/modulos/).
5. **Implante** seguindo o checklist da receita (caminho SaaS pronto ou stack prÃ³pria).
6. **MeÃ§a** todo mÃªs no **Painel de RecuperaÃ§Ã£o** (`app/painel.html`): abre o diagnÃ³stico salvo, recebe os nÃºmeros do mÃªs e mostra antes Ã— depois, % da meta, acumulado e bÃ´nus sÃ³ sobre o que Ã© atribuÃ­vel. Cobre a recorrÃªncia.

Kit comercial em [`kit-comercial/`](kit-comercial/): abordagem, preÃ§o, **gerador de proposta** (botÃ£o "Gerar proposta" no Raio-X), **contrato** e **termo LGPD** (modelos para o Brasil â€” revise com advogado).

## O que tem aqui

| Pasta | ConteÃºdo |
|---|---|
| `app/` | Raio-X (`index.html`), CaÃ§ador (`cacador.html`) e Painel de RecuperaÃ§Ã£o (`painel.html`) â€” interface em PT, EN e ES |
| `coletor/` | Scripts de lista de leads: CNPJ, OpenStreetMap, sites |
| `setores/` | Pacotes de setor: perguntas, fÃ³rmulas, % recuperÃ¡vel, como medir, receitas |
| `docs/ANALISE.md` | AnÃ¡lise profunda da tese, com nÃºmeros e fontes |
| `docs/ARQUITETURA.md` | Como o sistema Ã© montado, formato do pacote e roteiro |
| `docs/modulos/` | Receitas: CardÃ¡pio Vivo, Ganho e retenÃ§Ã£o de clientes, CobranÃ§a e pagamentos, Marketing local e comunidade, 100% canal prÃ³prio |
| `docs/TERMOS.md` | O que os termos do Google, Instagram, iFood, Rappi, Keeta e a LGPD permitem |
| `docs/ALTERNATIVAS-ABERTAS.md` | PeÃ§as de cÃ³digo aberto verificadas (licenÃ§a, atividade, risco) |
| `docs/origem/` | Os dois textos que deram origem ao projeto |
| `kit-comercial/` | Abordagem, objeÃ§Ãµes, precificaÃ§Ã£o |
| `tests/` | Testes do motor e da interface |

## Os 11 vazamentos do pacote restaurante

Marketplace cobrando de novo por cliente que jÃ¡ Ã© seu Â· taxas de cartÃ£o Â· antecipaÃ§Ã£o e conciliaÃ§Ã£o Â· juros e multas Â· clientes que nÃ£o voltam Â· ticket mÃ©dio baixo Â· desperdÃ­cio Â· compras sem cotaÃ§Ã£o Â· cardÃ¡pio vendendo o que dÃ¡ menos lucro Â· equipe presa em tarefa repetitiva Â· anÃºncio pagando por quem jÃ¡ Ã© cliente.

## Testes

```bash
npm test                       # motores (Raio-X e CaÃ§ador) + coletor, sem rede
NODE_PATH=<pasta>/node_modules npm run test:ui   # interface em file://, desktop e celular (precisa de playwright)
```

## Outro setor ou outro paÃ­s

Copie `setores/restaurante.js`, troque `id`, `mercado` e os dados. Outro idioma Ã© outro **mercado**: espanhol = AmÃ©rica Latina, inglÃªs = modelo global â€” cada um com plataformas, pagamentos e referÃªncias prÃ³prias. Ver [ARQUITETURA.md](docs/ARQUITETURA.md#mercados).

## Privacidade

Nada sai do navegador. Os nÃºmeros do cliente ficam no rascunho local e no `.json` que vocÃª salvar.

---

Projeto aberto do [INEMA.CLUB](https://inema.club) Â· licenÃ§a [MIT](LICENSE) Â· versÃ£o 0.8.1

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe