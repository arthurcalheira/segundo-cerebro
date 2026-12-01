---
tipo: decisao
data: 2026-11-30
status: valendo
fonte: conversa de 30/11
---
# Vitrine de upgrade no ar e cortesia que troca sozinha de plano

Continua [[2026-11-28-stories-no-fran-calheira-e-vitrine-de-upgrade]].

## Respostas dela (30/11)

- **Atendimento prioritário do Atelier:** fica como está ("mantem"), com o mesmo texto e no mesmo lugar.
- **Cortesia:** todo "Quero o <plano>" de quem está em cortesia leva à página de assinar, com o plano já escolhido.
- **Cortesia sem data e cortesia com assinatura viva** (a página de assinar recusava as duas): "Deixar trocar sozinha".

## Regra da troca (do Gerente, ela pode mudar)

- Só para um plano maior que o maior entre a cortesia e a assinatura que ela já paga.
- Cobra hoje o plano novo inteiro, só no cartão, sem teste grátis e sem proporcional; o ciclo começa no dia do pagamento.
- A cortesia só acaba quando o primeiro pagamento é confirmado; falhou ou desistiu, nada muda. A assinatura antiga é cancelada na troca, sem cobrar duas vezes.
- Ao abrir um pagamento novo, o anterior é fechado; se a Stripe não deixar fechar, o clique é recusado ("Tente de novo em alguns segundos").
- Se mesmo assim dois forem pagos, fica o do último plano escolhido; o outro é cancelado e a ficha da assinante pede o estorno à mão na Stripe.
- No 12x, o aceite do termo de compromisso fica registrado.
- Cortesia do Atelier: sem troca (não há plano maior).

## Onde está

- No ar desde 30/11, ~18h10 (`fb11870f`, com duas migrações que só acrescentam colunas). O QA recusou duas versões antes de aprovar.
- Não testado: a Stripe de verdade (nem em modo de teste). O Gerente acompanha a 1ª troca real.
- Ressalva baixa que ficou: num caso raro, a ficha pode anotar "troca da cortesia" numa assinatura comum; plano e cobrança ficam certos.
