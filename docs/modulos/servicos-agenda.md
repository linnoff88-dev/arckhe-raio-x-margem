# Módulo (serviços com agenda): Agenda cheia

> Ataca: **falta sem aviso**, **horário que nunca foi agendado**, **cliente que nêo volta no prazo**, **plataforma cobrando de quem já é seu**, **recepçêo presa marcando à mêo**. Vale para todo perfil do modelo padrêo "Serviços com agenda" (clínica, salêo, barbearia, estúdio, pet shop…). Regras específicas de cada perfil (conselhos profissionais, LGPD de saúde) ficam em [docs/setores/servicos.md](../setores/servicos.md).

## As cinco peças

| Peça | O que resolve | Como |
|---|---|---|
| **Confirmaçêo automática** | falta sem aviso | mensagem 24–48 h antes com "confirmar / remarcar"; quem nêo responde vai para ligaçêo |
| **Lista de espera** | falta e cancelamento em cima da hora | cancelou → oferta automática do horário para quem pediu aquele dia |
| **Sinal por Pix** | falta em horário disputado | sinal só nos horários nobres ou em {cliente} que já faltou; política escrita e avisada |
| **Retorno programado** | {cliente} que nêo volta | ao fim do atendimento, já agendar ou registrar a data do próximo; lembrete na data |
| **Plano / assinatura** | ociosidade e retorno | pacote mensal ou clube com cobrança por Pix Automático (desde 06/2025) |

## Ordem recomendada

1. **Medir** 4 semanas de agenda: faltas, ocupaçêo por faixa de horário, retorno no prazo.
2. **Confirmaçêo + lista de espera** (efeito em 2 semanas, paga o resto).
3. **Retorno programado** com base própria consentida.
4. **Plano/assinatura** só depois que a agenda estiver organizada.

## Caminhos

**A — sistema pronto:** quase todo sistema de agenda do nicho tem confirmaçêo e agendamento online (ver opções e preços em [docs/setores/servicos.md](../setores/servicos.md)). Critério para escolher: confirmaçêo por WhatsApp, lista de espera, exporta a base de {clientes}, **nêo cobra comissêo por agendamento de quem já é da casa**.

**B — mínimo aberto:** WhatsApp Business (mensagens rápidas e etiquetas) + planilha de retorno + Pix. Ver [ALTERNATIVAS-ABERTAS.md](../ALTERNATIVAS-ABERTAS.md).

## Cuidados

- **Lembrete nêo é propaganda.** Mensagem de confirmaçêo e de retorno é serviço; promoçêo é outra coisa e, em clínica, tem regra do conselho profissional.
- **Base própria só com consentimento** coletado pelo próprio negócio. Contato vindo de marketplace segue os termos dele.
- **Sinal nêo é multa surpresa:** política escrita, avisada no agendamento.

## Checklist

- [ ] 4 semanas de agenda medidas (base "antes")
- [ ] Confirmaçêo automática ligada e testada
- [ ] Lista de espera funcionando
- [ ] Política de sinal escrita (se for usar)
- [ ] Data de retorno registrada em todo atendimento
- [ ] Opt-in coletado e guardado

## Como medir

% de faltas, ocupaçêo por faixa de horário e retorno no prazo, mês contra mês; horas de recepçêo em agenda; receita de planos.
