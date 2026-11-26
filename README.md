ï»¿# Raio-X de Margem

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

[![Raio-X de Margem](guia/assets/banner.jpg)](https://inematds.github.io/raio-x-margem/guia/)

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/raio-x-margem/guia/** êÂ· App online: **https://inematds.github.io/raio-x-margem/app/**

ê°Å¸Å½Â¬ VêÂ­deo: https://www.youtube.com/watch?v=CtEveoP1r0s

**Kit aberto para encontrar onde um negêÂ³cio perde dinheiro, mostrar em reais, corrigir e provar o que voltou.**
Setores: **restaurante, hotel/pousada, clêÂ­nica, salêÂ£o** (e o modelo genêÂ©rico "serviêÂ§os com agenda"), em trêÂªs mercados: **Brasil (PT), AmêÂ©rica Latina (ES) e global (EN)**.

> NêÂ£o vende IA. NêÂ£o vende aplicativo. Vende **menos perda, mais margem, mais controle e mais recorrêÂªncia.**

## Achar o cliente: CaêÂ§ador de Margem

`coletor/` monta a lista de restaurantes de um bairro com **fontes abertas** (CNPJ da Receita + OpenStreetMap + site do prêÂ³prio restaurante, IA pela assinatura opcional) e `app/cacador.html` pontua, estima o potencial, gera a abordagem e acompanha cada lead atêÂ© o Raio-X. Passo a passo em [`coletor/README.md`](coletor/README.md).

## Coletar leads (em massa) e os limites

Um formulêÂ¡rio ou um comando por bairro e setor ê¢â¬â lista com fontes abertas, junta, prioriza por nome de fachada e enriquece:

```bash
python3 coletor/servidor.py          # tela em http://127.0.0.1:8790/app/coletar.html
bash coletor/rodar.sh --setor restaurante --uf PR --cidade Curitiba --bairro Batel --limite 30 --ia claude
```

**Daria para raspar Google Maps, Instagram, apps de delivery e sites de reserva ê¢â¬â o kit nêÂ£o raspa**, porque os termos proêÂ­bem e o risco cai em vocêÂª e no cliente. Para cada fonte hêÂ¡ um caminho alternativo (dado do dono, cadastro oficial, sinal indireto, API oficial, conferêÂªncia assistida): **[docs/FONTES-E-LIMITES.md](docs/FONTES-E-LIMITES.md)** êÂ· no guia: [Fontes e limites](https://inematds.github.io/raio-x-margem/guia/#fontes).

## Como usar num cliente (6 passos)

1. **Abra `app/index.html`** no navegador (duplo clique; funciona offline, sem instalar nada).
2. **Preencha com o dono**, com extrato do marketplace e da maquininha abertos. Campo que ele nêÂ£o sabe fica vazio.
3. **Imprima o relatêÂ³rio** (botêÂ£o *Imprimir relatêÂ³rio / PDF*) e **salve o diagnêÂ³stico** (.json) ê¢â¬â essa êÂ© a base "antes".
4. **Abra a receita** do vazamento de maior prioridade em [`docs/modulos/`](docs/modulos/).
5. **Implante** seguindo o checklist da receita (caminho SaaS pronto ou stack prêÂ³pria).
6. **MeêÂ§a** todo mêÂªs no **Painel de RecuperaêÂ§êÂ£o** (`app/painel.html`): abre o diagnêÂ³stico salvo, recebe os nêÂºmeros do mêÂªs e mostra antes êâ depois, % da meta, acumulado e bêÂ´nus sêÂ³ sobre o que êÂ© atribuêÂ­vel. Cobre a recorrêÂªncia.

Kit comercial em [`kit-comercial/`](kit-comercial/): abordagem, preêÂ§o, **gerador de proposta** (botêÂ£o "Gerar proposta" no Raio-X), **contrato** e **termo LGPD** (modelos para o Brasil ê¢â¬â revise com advogado).

## O que tem aqui

| Pasta | ConteêÂºdo |
|---|---|
| `app/` | Raio-X (`index.html`), CaêÂ§ador (`cacador.html`) e Painel de RecuperaêÂ§êÂ£o (`painel.html`) ê¢â¬â interface em PT, EN e ES |
| `coletor/` | Scripts de lista de leads: CNPJ, OpenStreetMap, sites |
| `setores/` | Pacotes de setor: perguntas, fêÂ³rmulas, % recuperêÂ¡vel, como medir, receitas |
| `docs/ANALISE.md` | AnêÂ¡lise profunda da tese, com nêÂºmeros e fontes |
| `docs/ARQUITETURA.md` | Como o sistema êÂ© montado, formato do pacote e roteiro |
| `docs/modulos/` | Receitas: CardêÂ¡pio Vivo, Ganho e retenêÂ§êÂ£o de clientes, CobranêÂ§a e pagamentos, Marketing local e comunidade, 100% canal prêÂ³prio |
| `docs/TERMOS.md` | O que os termos do Google, Instagram, iFood, Rappi, Keeta e a LGPD permitem |
| `docs/ALTERNATIVAS-ABERTAS.md` | PeêÂ§as de cêÂ³digo aberto verificadas (licenêÂ§a, atividade, risco) |
| `docs/origem/` | Os dois textos que deram origem ao projeto |
| `kit-comercial/` | Abordagem, objeêÂ§êÂµes, precificaêÂ§êÂ£o |
| `tests/` | Testes do motor e da interface |

## Os 11 vazamentos do pacote restaurante

Marketplace cobrando de novo por cliente que jêÂ¡ êÂ© seu êÂ· taxas de cartêÂ£o êÂ· antecipaêÂ§êÂ£o e conciliaêÂ§êÂ£o êÂ· juros e multas êÂ· clientes que nêÂ£o voltam êÂ· ticket mêÂ©dio baixo êÂ· desperdêÂ­cio êÂ· compras sem cotaêÂ§êÂ£o êÂ· cardêÂ¡pio vendendo o que dêÂ¡ menos lucro êÂ· equipe presa em tarefa repetitiva êÂ· anêÂºncio pagando por quem jêÂ¡ êÂ© cliente.

## Testes

```bash
npm test                       # motores (Raio-X e CaêÂ§ador) + coletor, sem rede
NODE_PATH=<pasta>/node_modules npm run test:ui   # interface em file://, desktop e celular (precisa de playwright)
```

## Outro setor ou outro paêÂ­s

Copie `setores/restaurante.js`, troque `id`, `mercado` e os dados. Outro idioma êÂ© outro **mercado**: espanhol = AmêÂ©rica Latina, inglêÂªs = modelo global ê¢â¬â cada um com plataformas, pagamentos e referêÂªncias prêÂ³prias. Ver [ARQUITETURA.md](docs/ARQUITETURA.md#mercados).

## Privacidade

Nada sai do navegador. Os nêÂºmeros do cliente ficam no rascunho local e no `.json` que vocêÂª salvar.

---

Projeto aberto do [INEMA.CLUB](https://inema.club) êÂ· licenêÂ§a [MIT](LICENSE) êÂ· versêÂ£o 0.8.1

---

Projeto  - ARCKHÉe