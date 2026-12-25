---
tipo: decisao
data: 2026-12-24
status: valendo
fonte: conversa de 24/12
---
# Promoções exclusivas de app (`(só no app)`) e deduplicação manual × automática

## Decisão dela (24/12)

- **Aprovação das melhorias de promoções de app e deduplicação ("pode melhorar isso tudo ai"):** após o banner `APP10` da FARM Rio abrir promoção automática sem peças e precisar de botão manual à parte, aprovou implementar o aviso automático de app na linha do cupom e eliminar a duplicação entre promoções manuais e automáticas do mesmo cupom.

## Como ficou

- **Linha do cupom com `(só no app)`:** quando a promoção é exclusiva de aplicativo (`OfferPromo.app === true`), a linha do cupom passa a sair `🎟️ Cupom: *APP10* (só no app)` (em peça única, conjunto e fallback sem link), mantendo `--cupom--` limpo e garantindo o aviso mesmo quando a assinante edita o título da promoção.
- **Detecção mais precisa (`isAppPromo`):** cupons `^app[a-z0-9]` (`APP10`, `APP5`, `APP35`) seguem sempre marcados como de app; corrigido o falso positivo para textos que valem "no site e no app".
- **Fim do botão duplicado (`withoutSupersededAutoPromos`):** quando já existe promoção manual ativa com peças para o mesmo `(storeId, coupon)`, a promoção automática correspondente deixa de aparecer duplicada no Catálogo, em Mensagens, nos Stories e na fila (`listLivePromos` filtra por padrão; telas administrativas e monitoramento continuam vendo tudo).
- **Conferente sem alerta repetido:** `site-check` suprime o alerta `sem_pecas` de uma promoção automática quando já há promoção manual ativa com peças para o mesmo cupom naquela loja.

**Onde entrou:** `32ddeed4` (`claude/app-cupom-dedup`, sem migração), no `master` e em produção em 24/12 ~13h57.

**Alternativas descartadas:** depender do título editável para avisar que o cupom é só no app e manter os dois botões (automático e manual) aparecendo ao mesmo tempo para as assinantes.
