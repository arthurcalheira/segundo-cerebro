---
tipo: decisao
data: 2026-12-06
status: valendo
fonte: conversa de 06/12
---
# Otimização geral do código em 4 pacotes, desligamento da Lojix e limpeza do disco

## Decisões dela (06/12)

- **4 pacotes de otimização aprovados:** após a auditoria completa do código e das métricas do banco de produção, aprovou executar os 4 pacotes em sequência (1 → 2 → 3 → 4), subindo cada pacote após QA e cópia de teste (regra de deploy sem perguntar de novo):
  1. **Pacote 1 — Estabilidade, proteção e correções críticas:** limites de memória/CPU e fila única para mídia pesada, desligamento limpo do worker, proteção contra travamento de banco e falhas no vídeo, ajustes na Stripe (cupom 100% e estorno), "Minhas mídias", catálogo em promoções grandes, múltiplas vitrines no mesmo número e correções de botões que travavam ou disparavam em dobro.
  2. **Pacote 2 — Velocidade do banco, servidor e disco:** cortar varreduras e gravações desnecessárias no banco, índices críticos, reduzir consultas repetidas e enxugar disco/cache de build.
  3. **Pacote 3 — Velocidade do site e do painel no celular:** remover fontes duplicadas, paralelizar o carregamento das telas, cortar leituras repetidas e carregar o editor de Stories sob demanda.
  4. **Pacote 4 — Limpeza e organização do código:** remover sobras antigas, unificar utilitários repetidos e dividir arquivos grandes.
- **Lojix:** aprovou desligar após a live de 03/12.
- **Limpeza do disco:** rodou o script de limpeza de cache de build do servidor (disco caiu de 75% → 63% com a limpeza das worktrees → 57% após o script dela).

## Onde entrou

- **Pacote 1:** no ar em 06/12, ~20h48 (`6d10382d`, aprovado pelo QA em 2ª rodada com 1 ressalva baixa pré-existente de notificações com várias vitrines no mesmo número).
- **Pacote 3:** entregue pela Engenharia 2 na branch `claude/otim-3-web-velocidade-mobile` (`16498924`), aguardando o **Pacote 2** (`claude/otim-2-banco-servidor-disco`, com a Engenharia) para integração e revisão conjunta pelo QA.
- **Pacote 4:** na fila após a subida de 2+3.
- **Lojix:** desligada em 06/12 (0 peças marcadas em FARM e FARM Etc).
