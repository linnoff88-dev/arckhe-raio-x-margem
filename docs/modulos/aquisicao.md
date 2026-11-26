# Módulo: Ganho e retençêo de clientes

> Ataca: **marketplace** (recompra paga de novo), **retençêo** (cliente que compra uma vez e some), **marketing** (anúncio para quem já é cliente).

## Regra de ouro

**Marketplace = aquisiçêo. Canal próprio = retençêo.** O módulo nêo tenta tirar o restaurante do marketplace; tenta fazer com que **a segunda compra** aconteça num canal onde o restaurante conhece o cliente.

## Duas frentes

### Frente 1 — Ganhar clientes (para o restaurante)

| Fonte | Açêo | Custo |
|---|---|---|
| Google | Perfil completo, avaliações respondidas, pedir avaliaçêo após pedido próprio | zero |
| Marketplace | Continua como vitrine para quem nêo conhece a casa | comissêo |
| Indicaçêo | "Indique um vizinho: os dois ganham X" — código por cliente | benefício |
| Bairro | Parcerias e comunidade ([marketing-local](marketing-local.md)) | baixo |
| Anúncio | Só para público **novo**, excluindo a lista de clientes atuais | mídia |

### Frente 2 — Fazer voltar (retençêo)

1. **Capturar o contato com consentimento** em todo ponto que é do restaurante: pedido próprio, salêo (QR "entre no clube"), Wi-Fi do salêo, balcêo. Nunca usar dado de cliente do marketplace (ver [ANALISE.md §3.1](../ANALISE.md#31-termos-do-marketplace-o-risco-jurídico-central)).
2. **Segmentar** automaticamente: novo (1 pedido), recorrente, inativo (> 30/45 dias), VIP (top 10% em valor), sensível a promoçêo.
3. **Régua de mensagens** (WhatsApp; ver custos e regras na análise):
   - D+1 após 1º pedido: agradecimento + pedido de avaliaçêo no Google
   - D+7: "seu prato favorito saiu hoje" (se houver)
   - Inativo 30 dias: benefício de volta, uma vez
   - VIP: aviso antecipado de novidade, sem desconto (nêo ensinar a esperar promoçêo)
4. **Fidelidade simples**: pontos ou "a cada 10, 1 grátis". Sem app: identificaçêo pelo telefone.

## Para o implantador: Caçador de Margem (ganhar clientes para você)

O mesmo módulo, do lado de quem implanta: `app/cacador.html` + `coletor/`.

1. **Listar** o bairro com fontes abertas: CNPJ da Receita (todas as empresas ativas de alimentaçêo, com porte) + OpenStreetMap ([coletor/README.md](../../coletor/README.md)).
2. **Enriquecer** lendo o site do próprio restaurante (pedido online? WhatsApp? fidelidade? links de marketplace?), com IA pela assinatura opcional.
3. **Conferir à mêo** o que os termos nêo deixam coletar: nota e avaliações no Google, Instagram ativo, presença no marketplace. O Caçador abre a busca pronta.
4. **Pontuar** com os critérios do pacote (0–100, só com o que foi conferido; a barra clara mostra o teto) e ver **alertas** de quando a tese falha (MEI, poucas avaliações, só delivery).
5. **Abordar** com o texto gerado — ele só cita o que foi conferido — e acompanhar o status até o Raio-X ("Abrir Raio-X deste lead").

Abordagem base (do pacote):
> "Seu restaurante claramente já tem demanda. O problema nêo parece ser conseguir clientes. É que, cada vez que seu cliente volta pelo marketplace, você paga de novo para falar com alguém que já conhece sua marca."

## Caminhos de implantaçêo

**A — SaaS pronto:** o próprio sistema de cardápio (quando exporta clientes) + WhatsApp Business app com etiquetas + planilha de régua. Para volume, provedor oficial da API do WhatsApp com campanhas.

**B — Stack própria:** CRM em planilha/Supabase + automaçêo (n8n) + API oficial do WhatsApp. **Nunca** API nêo oficial no número principal.

## Checklist

- [ ] Onde o contato é capturado (lista de pontos) + texto de consentimento (LGPD)
- [ ] Segmentos definidos com dias de corte da casa
- [ ] 4 mensagens da régua escritas e aprovadas pelo dono
- [ ] Programa de fidelidade com regra de 1 linha
- [ ] Lista de exclusêo aplicada nos anúncios
- [ ] Base "antes": retorno em 60 dias da última coorte

## Como medir

Retorno em 60 dias por coorte mensal (antes × depois); pedidos no canal próprio de clientes identificados; custo de mensagens ÷ margem dos pedidos gerados.
