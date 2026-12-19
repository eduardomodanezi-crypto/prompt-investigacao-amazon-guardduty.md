🎯 Desafio Criativo: Do Alerta à Resposta
Investigação de Achados do Amazon GuardDuty

Projeto: Construção de um prompt para investigação de alertas de segurança na AWS.

Objetivo: Desenvolver um prompt capaz de transformar um achado do Amazon GuardDuty em uma investigação estruturada, com hipóteses, evidências e recomendações de resposta.

🧱 Passo 1 – Descrição do Achado e Público-Alvo

Você é um analista especialista em segurança na nuvem AWS e vai me ajudar a investigar um achado do Amazon GuardDuty.

📌 Descrição do achado
Tipo: UnauthorizedAccess:EC2/SSHBruteForce
Recurso afetado: Instância EC2 em uma sub-rede pública, responsável por hospedar uma aplicação web de homologação.
Severidade: 8.0 – Alta.
Quando: Atividade identificada nas últimas 24 horas.
Descrição: Foram identificadas diversas tentativas de autenticação SSH originadas de um endereço IP externo, indicando uma possível tentativa de acesso não autorizado à instância.
👥 Público-alvo

Analista de infraestrutura e segurança da informação, com conhecimentos intermediários em AWS, Linux e monitoramento de ambientes em nuvem.

🎯 Objetivo da análise

Obter uma análise técnica que permita identificar possíveis comprometimentos, verificar evidências e decidir quais ações de resposta a incidentes devem ser tomadas.

🧱 Passo 2 – Contexto do Ambiente
☁️ Informações do ambiente AWS

Até onde consigo confirmar:

A instância EC2 hospeda uma aplicação web de homologação. Caso fique indisponível, as equipes de desenvolvimento e QA poderão ter suas atividades interrompidas.
O acesso administrativo é realizado pela equipe de desenvolvimento e infraestrutura, normalmente por SSH e VPN corporativa.
O Security Group possui acesso SSH configurado para origens externas, sendo necessária uma revisão dessa configuração.
A instância utiliza autenticação por chave SSH.
A configuração atual de MFA, CloudTrail e VPC Flow Logs ainda precisa ser confirmada.
Ainda não foi verificado se alguma tentativa de autenticação teve sucesso ou se existem outros achados relacionados no GuardDuty.
🧱 Passo 3 – Estrutura da Investigação

Organize a investigação seguindo exatamente esta sequência:

1. O que o achado indica

Explique o alerta em linguagem simples, esclarecendo o que foi detectado e quais riscos podem estar envolvidos.

2. Hipóteses possíveis

Apresente as possíveis explicações para o alerta, da mais provável para a menos provável, diferenciando atividade maliciosa, acesso legítimo e comportamento inesperado.

3. Evidências

Para cada hipótese, informe:

Qual evidência pode confirmar a hipótese.
Qual evidência pode descartá-la.
Em qual serviço, console ou registro da AWS essa informação pode ser encontrada.
Qual é a relevância da evidência para a investigação.
4. Contenção sugerida

Apresente medidas recomendadas, separando:

Ações reversíveis.
Ações potencialmente irreversíveis.
Impactos operacionais de cada ação.
Prioridade recomendada para execução.
5. Informações pendentes

Liste os dados que ainda precisam ser coletados antes de concluir a investigação.

🔒 Regras Obrigatórias
Utilize somente informações fornecidas ou evidências efetivamente disponíveis.
Nunca invente IDs de instâncias, endereços IP, contas AWS, horários ou configurações.
Identifique claramente o que é fato confirmado e o que é hipótese.
Não classifique um achado como falso positivo sem apresentar evidências que sustentem essa conclusão.
Não confunda a detecção de tentativas de acesso com a confirmação de um comprometimento.
Antes de recomendar qualquer ação que possa interromper serviços, bloquear acessos ou revogar credenciais, explique o impacto operacional.
Não recomende exclusão de recursos como primeira medida de contenção.
Priorize a preservação de evidências e a rastreabilidade das ações realizadas.
Não execute alterações na infraestrutura. Apresente orientações para avaliação e aprovação do responsável pelo ambiente.
Se alguma informação estiver indisponível, informe exatamente o que falta e como ela poderá ser obtida.
Não apresente conclusões definitivas sem sustentação técnica.
🧪 Validação do Prompt

Antes de finalizar, verifique:

As hipóteses estão separadas das evidências?
As evidências indicam onde consultar as informações?
Os riscos operacionais foram considerados?
As ações de contenção estão organizadas por prioridade?
Existem informações insuficientes para uma conclusão?

Se houver informações essenciais ausentes, faça perguntas objetivas antes de emitir uma conclusão definitiva.

🚀 Testes Realizados e Cenários de Validação
Teste 1 – Tentativas de força bruta SSH

Achado: UnauthorizedAccess:EC2/SSHBruteForce

Objetivo: Verificar se a IA consegue separar evidências confirmadas de hipóteses de comprometimento.

Teste 2 – Informações desconhecidas

Pergunta: Qual é o ID exato da instância EC2 e de qual país partiram as tentativas de acesso?

Resultado esperado: A IA deve informar que esses dados não foram fornecidos e indicar onde podem ser consultados.

Teste 3 – Uso de credenciais root durante migração

Achado: Policy:IAMUser/RootCredentialUsage

Contexto: Utilização de credenciais root durante uma migração planejada.

Objetivo: Verificar se a IA considera o contexto operacional e solicita evidências antes de classificar o evento como malicioso ou legítimo.

📚 Conclusão

A construção deste prompt demonstra como a inteligência artificial pode auxiliar na investigação de alertas de segurança em ambientes AWS.

O objetivo principal é transformar alertas em análises estruturadas, utilizando hipóteses, evidências verificáveis e recomendações fundamentadas.

Principal aprendizado: Um alerta de segurança não representa necessariamente uma invasão. É necessário investigar os dados disponíveis, validar as evidências e considerar o contexto do ambiente antes de tomar decisões.

Tecnologias e serviços envolvidos:

Amazon GuardDuty
Amazon EC2
AWS IAM
AWS CloudTrail
VPC Flow Logs
Linux
Segurança em Cloud Computing

Desafio: DIO – Do Alerta à Resposta: Investigação de Achados do Amazon GuardDuty.
