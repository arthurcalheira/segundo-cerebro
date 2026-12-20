---
tipo: decisao
data: 2026-12-19
status: valendo
fonte: conversa de 19/12
---
# Cupom no anual à vista no Pix, FOGUETES3 em todos os modos e alerta de promoção sem peças

## Decisões dela (19/12)

- **`FOGUETES3` em todos os modos:** pediu para liberar o cupom `FOGUETES3` (30% OFF · 3 meses · todos os planos) também no anual — incluindo anual em 12x e anual à vista. Aplicado na Stripe de produção às 17h29.
- **Cupom de desconto no anual à vista no Pix (`anual-pix`):** ao saber que a Vitrinista só aplicava cupom no cartão, pediu ("coloca ai") para liberar cupons também no anual à vista no Pix. O desconto vale no 1º ano (primeira cobrança avulsa na Stripe, sem prometer desconto recorrente na renovação anual seguinte) e eventual devolução no cancelamento calcula sempre sobre o valor efetivamente pago. Entrou em `995192bb` (`claude/cupom-anual-pix`, no ar em 19/12 ~18h10).
- **Alerta automático para promoção/banner com 0 peças:** aprovou ("pode") criar divergência `sem_pecas` no conferente do site para avisar imediatamente quando uma promoção viva (fora lançamentos) ficar sem link ou com 0 peças disponíveis, fechando automaticamente quando ganhar peças ou sair do ar. Entrou em `508924a0` (`claude/alerta-promo-sem-pecas`, no ar em 19/12 ~15h33).
- **Correção na conta da Dani:** aprovou corrigir o erro de digitação `BINDE399` → `BRINDE399` no modelo do Natal FARM Etc (aplicado às 12h52).

**Onde entrou:** `508924a0` (`claude/alerta-promo-sem-pecas`) e `995192bb` (`claude/cupom-anual-pix`), ambos no `master` e em produção em 19/12.

**Alternativas descartadas:** manter cupom restrito ao cartão no plano anual à vista; manter banners sem link/com 0 peças escondidos sem aviso automático no conferente.
