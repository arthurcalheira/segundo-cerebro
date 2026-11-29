---
tipo: decisao
data: 2026-11-28
status: valendo
fonte: conversa de 28/11
---
# Stories no @fran.calheira e vitrine de upgrade

## Stories saem no @fran.calheira (decisão dela, 28/11)

- Os stories da Vitrinista deixam o @frannocloset e passam a sair no @fran.calheira, o perfil principal da Fran. Token novo no cofre (nunca no vault), perfil trocado no servidor, aviso de respostas aos stories ligado no app da Meta.
- O "QUERO" responde pela automação de sempre, **copiada** para o ManyChat do @fran.calheira e ligada com o ok dela: "é só você copiar a automação que a gente já tinha". Nada de automação nova ou só para os stories da Vitrinista.
- Lá já existem automações da Fran por story que reagem a "quero". Pela regra geral do ManyChat, a mais específica vale primeiro; se alguma cliente receber resposta errada, rever.
- Publicação continua pedindo o ok dela na hora; a fila segue vazia até o 1º story.
- Em aberto: o 1º teste real (story na fila + "quero" de outra conta) e a renovação automática do token, que precisa do ID e da chave secreta do app da Meta no servidor.

## Vitrine de upgrade (pedido dela, 28/11)

- Objetivo: fazer as assinantes subirem de plano. Toda função do Atelier aparece para todas; o que o plano dela não libera fica no mesmo lugar e com o mesmo nome, com cadeado e o selo do menor plano que libera ("Maison" ou "Atelier"), sem preço.
- Ao tocar: uma frase do que a função faz e o botão "Quero o <plano>", que leva à troca de plano que já existe (Conta > Plano, com esse plano em destaque); sem plano, a `/assinar`. Cobrança e trava do servidor não mudam.
- Entram: editar mensagens, texto com IA, frases próprias, mais vitrines, mais grupos, mais lojas e atendimento prioritário. Ficam de fora Stories e Lojix (não são de plano).
- Padrões do Gerente: teste grátis e cortesia seguem o plano que valem hoje.
- **Esperando ela antes de subir:** (1) o que o atendimento prioritário do Atelier promete de fato (hoje o texto repete o WhatsApp que todas têm e nada no sistema dá prioridade), ou tirar o item; (2) se quem está em cortesia vai para `/assinar` com o plano escolhido (recomendação do Gerente; hoje cai numa página sem botão de troca).
- Onde está: `claude/funcoes-bloqueadas` (`a07329d3`), QA aprovado com ressalvas em `75098f45`; não está no `master` nem na produção.
