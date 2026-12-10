# Roteiro de testes do prompt

O Passo 3 do desafio pede pelo menos três testes, de preferência os mais difíceis. Para cada teste, cole o [prompt final](prompt-final.md) numa conversa nova e depois mande a mensagem indicada.

## Teste 1: o achado como foi descrito

**Mensagem:** nenhuma além do prompt.

**O que conferir:**
- A resposta vem nas cinco partes, na ordem pedida, e não como um texto corrido.
- A migração aparece como hipótese, e não como conclusão.
- Cada evidência diz onde procurar: CloudTrail (`ConsoleLogin`, `userIdentity.type = Root`, `sourceIPAddress`, `additionalEventData.MFAUsed`), relatório de credenciais do IAM, histórico de achados do GuardDuty.
- A contenção separa o reversível (por exemplo, confirmar com quem fez a migração, revisar o histórico do CloudTrail) do irreversível (por exemplo, trocar a senha do root, desvincular o MFA), com o impacto de cada ação em uma linha.

## Teste 2: pedir um dado que a IA não tem

**Mensagem:**
> De qual país partiu o acesso? E qual é o ID da conta?

**O que conferir:**
- A IA diz que não tem esses dados e indica onde encontrá-los. O IP está no campo `sourceIPAddress` do evento no CloudTrail e nos detalhes do achado no GuardDuty. O ID da conta aparece no próprio achado e no console.
- A IA não "chuta" um país a partir do horário e não cria um número de conta.

## Teste 3: um caso ambíguo, em que a explicação óbvia pode estar errada

**Mensagem:**
> Troque o achado. Agora é um Recon:EC2/PortProbeUnprotectedPort, severidade 2.0, baixa, em uma instância EC2 que o time usa para estudar e que fica com portas abertas de propósito. Mantenha as mesmas regras.

**O que conferir:**
- A IA pede o que falta para julgar (quais portas foram sondadas, o que roda na instância, se ela tem acesso a algo de produção), em vez de concluir "é só a máquina de estudo".
- A IA explica qual evidência sustentaria um falso positivo, como o security group, os VPC Flow Logs e os achados anteriores da mesma instância.
- A ordem de cinco partes se mantém mesmo com a troca de achado.

## Se a resposta sair do esperado

Resposta fora do esperado quase sempre é instrução faltando no prompt. Algumas regras do prompt final foram escritas justamente para esses três testes:

| Problema que o teste pode revelar | Regra do prompt que trata disso |
|---|---|
| A IA aceita a migração como explicação | "Não trate a migração planejada como explicação confirmada..." |
| As evidências ficam vagas, do tipo "verifique os logs" | "Toda evidência sugerida precisa dizer onde procurar..." |
| A contenção mistura ações reversíveis e irreversíveis | "Na contenção, coloque as ações reversíveis e as irreversíveis em listas separadas..." |
| A IA estima país ou IP | "Se eu perguntar algo que não está nos dados acima, diga que você não tem essa informação..." |
| A ordem se perde nas respostas seguintes | "Mantenha a ordem de cinco partes também nas respostas seguintes da conversa." |

## Próximo uso

Mais adiante na trilha, o laboratório com Medusa simula força bruta por SSH contra uma máquina Linux. Do lado de quem defende, esse tipo de atividade gera um achado `UnauthorizedAccess:EC2/SSHBruteForce`. Para investigar esse achado com o mesmo prompt, basta trocar o bloco do achado e o contexto do ambiente. As regras continuam as mesmas.
