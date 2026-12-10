# Do Alerta à Resposta: prompt para investigar um achado do Amazon GuardDuty

Entrega do desafio criativo da DIO. É um prompt que transforma um achado do Amazon GuardDuty numa investigação organizada, com hipóteses, evidências e onde procurar cada uma delas, contenção e o que falta para fechar o caso.

**➡️ [Prompt final](prompt-final.md)**

## O caso escolhido

`Policy:IAMUser/RootCredentialUsage`: chamadas de API com as credenciais do usuário root numa conta de produção, fora do horário comercial, na mesma semana de uma migração planejada de buckets do S3.

Escolhi um caso ambíguo porque, nele, é fácil concluir rápido demais que "foi a migração". O prompt obriga a IA a tratar essa explicação como hipótese até que uma evidência a confirme.

## Como o prompt foi montado

| Passo | O que entrou no prompt |
|---|---|
| 1. Achado e leitor | Tipo, recurso, severidade, janela de tempo, descrição do GuardDuty, quem lê e qual decisão essa pessoa precisa tomar |
| 2. Ambiente, formato e limites | O que a conta faz, quem usa o root, controles já existentes, o que ainda não foi verificado, a resposta em cinco partes e as regras contra dados inventados |
| 3. Testes e refinamento | Regras extras para os casos difíceis: a migração como hipótese, evidências com nome de serviço, de log e de campo, contenção em listas separadas e a ordem mantida em toda a conversa |

O roteiro dos três testes está em [testes.md](testes.md).

## O princípio por trás

Um achado do GuardDuty é uma suspeita, não um veredito. O prompt autoriza a IA a perguntar e a proíbe de inventar. Assim, a análise não soa confiante sem ter base, e ninguém derruba o recurso errado às três da manhã.
