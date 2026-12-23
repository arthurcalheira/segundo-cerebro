---
tipo: decisao
data: 2026-12-22
status: valendo
fonte: conversa de 22/12
---
# Redefinição de senha por e-mail com código ("Esqueci minha senha")

## Decisão dela (22/12)

- **Troca de senha autônoma por e-mail e código:** após uma assinante esquecer a senha e precisar chamar no WhatsApp, pediu um fluxo de "Esqueci minha senha" por e-mail com código para que as assinantes consigam trocar a senha sozinhas sem depender de atendimento manual.
- **Autorização de deploy:** autorizou subir direto para produção assim que passasse pela aprovação final do QA e validação na cópia de teste.

## Como ficou

- Na tela de entrar (`/entrar`), há o link **Esqueci minha senha** levando a `/esqueci-senha` (fluxo em duas etapas, mais o atalho "Já tenho o código").
- O código tem **6 dígitos numéricos**, vale **15 minutos**, aceita até **5 tentativas** e respeita espera de **60 segundos** entre reenvios (com trava de concorrência no banco para evitar disparos duplicados).
- O disparo usa o e-mail da Vitrinista já ligado no servidor, com template botânico; não revela se um e-mail tem conta ativa e encerra todas as sessões anteriores da conta ao salvar a nova senha.
- O WhatsApp e o e-mail de suporte ficaram discretos no rodapé apenas para quem perdeu acesso ao próprio e-mail.

**Onde entrou:** `05f9158f` (`claude/esqueci-senha-email`, migração `0103_password_reset_codes.sql`), no `master` e em produção em 22/12 ~19h43.

**Alternativas descartadas:** manter a troca de senha dependente de senha provisória manual via suporte no WhatsApp.
