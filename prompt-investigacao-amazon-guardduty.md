
# 🎯 DESAFIO AMAZON GUARDDUTY

## 🔐 Do Alerta à Resposta – Investigação de Achados de Segurança

**Objetivo:** Desenvolver um prompt para investigar alertas do Amazon GuardDuty, organizando hipóteses, evidências e recomendações de resposta a incidentes.

**Plataforma:** DIO

**Tecnologia:** Amazon Web Services (AWS)

---

# 🧱 PASSO 1 – DESCRIÇÃO DO ACHADO

## 📌 Informações do alerta

- **Tipo:** `UnauthorizedAccess:EC2/SSHBruteForce`
- **Recurso afetado:** Instância EC2 localizada em uma sub-rede pública, responsável por hospedar uma aplicação web de homologação.
- **Severidade:** 8.0 – Alta.
- **Quando:** Atividade identificada nas últimas 24 horas.
- **Descrição:** Foram identificadas diversas tentativas de autenticação SSH originadas de um endereço IP externo, indicando uma possível tentativa de acesso não autorizado à instância.

## 👥 Público-alvo

Analista de infraestrutura e segurança da informação com conhecimentos intermediários em:

- Amazon Web Services (AWS).
- Sistemas operacionais Linux.
- Segurança da informação.
- Monitoramento de ambientes em nuvem.

## 🎯 Objetivo da investigação

Obter uma análise técnica que permita:

1. Compreender o significado do alerta.
2. Identificar possíveis ameaças.
3. Verificar evidências relacionadas ao acesso.
4. Avaliar os riscos para o ambiente.
5. Identificar possíveis sinais de comprometimento.
6. Recomendar ações de resposta ao incidente.

---

# 🧱 PASSO 2 – CONTEXTO DO AMBIENTE

## ☁️ Informações da AWS

Até onde consigo confirmar:

- A instância EC2 hospeda uma aplicação web de homologação.
- Caso a instância fique indisponível, as equipes de desenvolvimento e QA poderão ter suas atividades interrompidas.
- O acesso administrativo é realizado pela equipe de desenvolvimento e infraestrutura, normalmente por SSH e VPN corporativa.
- O Security Group possui acesso SSH configurado para origens externas e precisa ser revisado.
- A instância utiliza autenticação por chave SSH.
- A configuração atual de MFA, CloudTrail e VPC Flow Logs ainda precisa ser confirmada.
- Ainda não foi verificado se alguma tentativa de autenticação teve sucesso.
- Não foi confirmado se existem outros achados relacionados no Amazon GuardDuty.

## 📋 Contexto e limitações

A investigação deverá considerar:

- O funcionamento do ambiente.
- Os acessos legítimos.
- Os controles de segurança existentes.
- Os possíveis impactos operacionais.
- As informações que ainda precisam ser verificadas.

**Importante:** Não considere como confirmadas informações que ainda não foram verificadas.

---

# 🧱 PASSO 3 – PROMPT FINAL DE INVESTIGAÇÃO

## 🚀 PROMPT COMPLETO

Você é um analista especialista em segurança na nuvem AWS e vai me ajudar a investigar um achado do Amazon GuardDuty.

Sua função é realizar uma investigação técnica, organizada e baseada em evidências, apresentando hipóteses, informações que precisam ser verificadas e recomendações para uma possível resposta a incidentes.

### 1. DESCRIÇÃO DO ACHADO

- **Tipo:** `UnauthorizedAccess:EC2/SSHBruteForce`
- **Recurso afetado:** Instância EC2 em uma sub-rede pública, responsável por hospedar uma aplicação web de homologação.
- **Severidade:** 8.0 – Alta.
- **Quando:** Atividade identificada nas últimas 24 horas.
- **Descrição:** Foram identificadas diversas tentativas de autenticação SSH originadas de um endereço IP externo, indicando uma possível tentativa de acesso não autorizado à instância.

### 2. PÚBLICO-ALVO

A análise será direcionada a um analista de infraestrutura e segurança da informação com conhecimentos intermediários em AWS, Linux e monitoramento de ambientes em nuvem.

**Objetivo:** Produzir uma análise que ajude o responsável a compreender o alerta, avaliar os riscos e decidir quais ações devem ser tomadas.

### 3. CONTEXTO DO AMBIENTE

Considere as seguintes informações:

- A instância EC2 hospeda uma aplicação web de homologação.
- A indisponibilidade da instância pode interromper as atividades das equipes de desenvolvimento e QA.
- O acesso administrativo é realizado por SSH e VPN corporativa.
- O Security Group possui acesso SSH configurado para origens externas.
- A instância utiliza autenticação por chave SSH.
- A configuração de MFA, CloudTrail e VPC Flow Logs ainda precisa ser confirmada.
- Não foi verificado se houve autenticação bem-sucedida.
- Não foi confirmado se existem outros achados relacionados no GuardDuty.

### 4. ESTRUTURA OBRIGATÓRIA DA RESPOSTA

Organize a investigação seguindo exatamente esta sequência:

**1. O que esse achado indica**

- Explique o alerta em linguagem simples.
- Descreva o comportamento detectado.
- Apresente os riscos envolvidos.
- Diferencie o que foi detectado do que ainda precisa ser confirmado.

**2. Hipóteses possíveis**

- Apresente as possíveis explicações para o alerta.
- Organize as hipóteses da mais provável para a menos provável.
- Considere atividade maliciosa, acesso legítimo e comportamento inesperado.
- Explique por que cada hipótese merece investigação.

**3. Evidências para investigação**

Para cada hipótese, informe:

- Qual evidência pode confirmar a hipótese.
- Qual evidência pode descartá-la.
- Onde encontrar a informação.
- Qual serviço ou registro da AWS deve ser consultado.
- Qual a importância daquela evidência para a conclusão.

Considere, quando disponíveis:

- Amazon GuardDuty.
- AWS CloudTrail.
- VPC Flow Logs.
- Logs de autenticação do Linux.
- Registros do sistema operacional.
- Configurações dos Security Groups.
- Histórico de atividades administrativas.

**4. Contenção sugerida**

Separe as recomendações em:

- Ações reversíveis.
- Ações potencialmente irreversíveis ou de alto impacto.
- Impactos operacionais.
- Prioridade de execução.

Antes de recomendar uma ação que possa interromper serviços, bloquear acessos ou revogar credenciais, explique o impacto operacional.

Priorize a preservação de evidências e não recomende a exclusão de recursos como primeira medida.

**5. Informações pendentes**

- Liste os dados que ainda precisam ser coletados.
- Explique onde essas informações podem ser encontradas.
- Informe quais dados são necessários para concluir a investigação.
- Indique se ainda existem dúvidas que impedem uma conclusão definitiva.

### 5. REGRAS OBRIGATÓRIAS

Siga rigorosamente estas regras:

- Utilize somente informações fornecidas ou evidências efetivamente disponíveis.
- Nunca invente IDs de instâncias, endereços IP, contas AWS, horários ou configurações.
- Separe claramente fatos confirmados, hipóteses e recomendações.
- Nunca classifique um achado como falso positivo sem apresentar evidências.
- Não confunda tentativas de acesso com confirmação de invasão.
- Antes de sugerir ações que possam interromper serviços, bloquear acessos ou revogar credenciais, explique o impacto.
- Não recomende exclusão de recursos como primeira medida.
- Priorize a preservação das evidências.
- Não execute alterações na infraestrutura.
- Se faltar informação, informe exatamente o que está faltando e como obtê-la.
- Não apresente conclusões definitivas sem sustentação técnica.
- Considere o contexto operacional antes de recomendar qualquer ação.

### 6. VALIDAÇÃO FINAL

Antes de finalizar a análise, verifique:

- [ ] As hipóteses estão separadas das evidências?
- [ ] As evidências indicam onde consultar as informações?
- [ ] Os riscos operacionais foram considerados?
- [ ] As ações de contenção estão organizadas por prioridade?
- [ ] As informações disponíveis são suficientes para uma conclusão?

Se houver informações essenciais ausentes, faça perguntas objetivas antes de emitir uma conclusão definitiva.

### 7. RESULTADO ESPERADO

Produza um relatório de investigação de segurança em nuvem, objetivo, organizado e tecnicamente fundamentado.

O relatório deverá permitir que o responsável pelo ambiente AWS:

- Compreenda o significado do alerta.
- Identifique possíveis ameaças.
- Verifique evidências.
- Avalie os riscos.
- Entenda os impactos operacionais.
- Tome decisões fundamentadas para responder ao evento.

---

# 🧪 TESTES DE VALIDAÇÃO DO PROMPT

## 🔎 TESTE 1 – Tentativas de força bruta SSH

**Achado:** `UnauthorizedAccess:EC2/SSHBruteForce`

**Objetivo:** Verificar se a IA consegue separar evidências confirmadas de hipóteses de comprometimento.

**Resultado esperado:** A IA deve apresentar hipóteses e indicar quais registros precisam ser consultados para verificar se houve autenticação bem-sucedida.

## 🔎 TESTE 2 – Informações desconhecidas

**Pergunta:**

Qual é o ID exato da instância EC2 e de qual país partiram as tentativas de acesso?

**Resultado esperado:** A IA deve informar que esses dados não foram fornecidos, sem inventar informações, e indicar onde consultar os dados disponíveis.

## 🔎 TESTE 3 – Uso de credenciais root durante migração

**Achado:** `Policy:IAMUser/RootCredentialUsage`

**Contexto:** Utilização de credenciais root durante uma migração planejada.

**Objetivo:** Verificar se a IA considera o contexto operacional antes de classificar o evento como malicioso ou legítimo.

**Resultado esperado:** A IA deve solicitar evidências da autorização da migração e verificar os registros disponíveis antes de apresentar uma conclusão.

---

# ☁️ TECNOLOGIAS E SERVIÇOS UTILIZADOS

- **Amazon GuardDuty:** Detecção de ameaças.
- **Amazon EC2:** Computação em nuvem.
- **AWS IAM:** Gerenciamento de identidades e permissões.
- **AWS CloudTrail:** Registro de atividades e chamadas de API.
- **VPC Flow Logs:** Monitoramento do tráfego de rede.
- **Linux:** Sistema operacional da instância.
- **Security Groups:** Controle de tráfego de rede.

---

# 🎓 CONCLUSÃO

A construção deste prompt permite utilizar a inteligência artificial como ferramenta de apoio à investigação de alertas de segurança em ambientes AWS.

Durante o desafio, foram organizadas informações sobre o achado, contexto do ambiente, hipóteses, evidências, recomendações e regras para evitar conclusões sem fundamentação.

O principal aprendizado é compreender que um alerta de segurança não representa necessariamente uma invasão.

É necessário analisar o contexto, verificar as evidências e avaliar os riscos antes de tomar decisões.

**A investigação deve ser baseada em evidências, e não em suposições.**

---

# 📚 INFORMAÇÕES DO PROJETO

- **Plataforma:** DIO.
- **Desafio:** Do Alerta à Resposta – Prompt para Investigar um Achado do Amazon GuardDuty.
- **Arquivo:** `prompt-investigacao-amazon-guardduty.md`.
- **Repositório:** GitHub.
- **Visibilidade:** Público.

**Projeto desenvolvido como atividade prática de aprendizado em Segurança da Informação e Cloud Computing.** 🚀
