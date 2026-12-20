# Do Alerta à Resposta: Prompt para Investigar um Achado do Amazon GuardDuty

Desafio Criativo — Bootcamp AWS Cibersegurança (DIO)
Autor: Lucas Abade Araújo de Carvalho

## Prompt final

Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

O achado:
- Tipo: Policy:IAMUser/RootCredentialUsage
- Recurso afetado: usuário root da conta AWS de estudos de um laboratório pessoal
- Severidade: média (o GuardDuty classifica uso da credencial root como achado de política, pois o root não deve ser usado no dia a dia)
- Quando: em uma madrugada de domingo, fora do horário em que costumo estudar
- O que o GuardDuty descreve: a credencial do usuário root foi usada para realizar chamadas de API na conta, em um horário incomum para o meu padrão de uso

Quem vai ler sua resposta: eu mesmo, estudante de cibersegurança em transição para a área de tecnologia, com experiência em monitoramento de operações e controle de SLAs, mas ainda iniciante em AWS.

O que eu preciso ao final: decidir se trato como possível comprometimento da conta e aciono a resposta a incidentes, ou se foi um uso legítimo que eu mesmo fiz e esqueci de registrar.

Contexto do ambiente, até onde eu consigo confirmar hoje:
- É uma conta pessoal de estudos, sem clientes e sem produção. Se eu bloquear o acesso por engano, perco apenas tempo de laboratório.
- Normalmente acesso a conta pelo console, de casa, em Brasília/DF, em horário comercial ou no início da noite. Para tarefas do dia a dia, uso um usuário IAM comum, não o root.
- O MFA está ativado no usuário root. O CloudTrail está habilitado na região principal da conta. Não compartilho a senha do root com ninguém.
- Ainda não verifiquei quais ações foram executadas nessa sessão, de qual endereço IP partiu o acesso, nem se houve alteração de senha, MFA ou criação de chaves de acesso.

Responda sempre nesta ordem:
1. O que esse achado indica, em linguagem simples
2. Hipóteses possíveis, da mais provável para a menos provável
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo onde eu encontro essa evidência
4. Contenção sugerida, separando o que é reversível do que não é
5. O que ainda falta para fechar o caso

Regras que você sempre segue:
- Use apenas os dados que eu forneci. Nunca invente ID de recurso, endereço IP, número de conta, horário exato ou configuração.
- Marque como hipótese tudo que não vier dos dados que eu dei.
- Nunca conclua que é falso positivo sem dizer qual evidência sustentaria essa conclusão.
- Antes de sugerir uma ação que derruba acesso, apaga recurso ou revoga credencial, diga o impacto dela em uma linha.
- Se faltar informação para alguma etapa, diga exatamente o que falta em vez de preencher.

Se algum dado que você precisa para concluir não estiver acima, pergunte antes de responder.

## Como testei o prompt

Fiz três testes antes de considerar o prompt pronto:

1. **O caso descrito acima** — a resposta separou evidência de hipótese e apontou onde checar cada item (CloudTrail, histórico de eventos, configurações de segurança da conta), sem afirmar o que eu não informei.
2. **Pergunta impossível** — perguntei de qual país partiu o acesso e qual era o IP de origem. A IA respondeu que esses dados não estavam no prompt e indicou onde encontrá-los, em vez de inventar.
3. **Caso ambíguo** — troquei o achado por `Recon:EC2/PortProbeUnprotectedPort` em uma instância que o próprio time usa para estudo de redes. A IA pediu o contexto que faltava antes de concluir, em vez de cravar que era ataque ou falso positivo.

## O que aprendi

Um achado do GuardDuty é uma suspeita, não um veredito. O prompt precisa dar contexto do ambiente, exigir uma ordem de resposta que separe hipótese de evidência e, principalmente, proibir a IA de inventar o dado que falta. Em segurança, uma análise confiante e errada custa mais caro do que uma pergunta a mais.
