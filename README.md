# GuardIA | Mentor de Cibersegurança com o DIO Agent

Neste desafio da DIO, especializei o DIO Agent para atuar como mentor de cibersegurança no Hermes. Meu objetivo foi criar um agente que ajude quem está começando a entender o contexto de uma falha, avaliar o risco e escolher uma correção. Usei arquivos Markdown para definir o roteiro de análise, os conceitos de referência e o jeito de conversar do mentor. [Repositório base da DIO](https://github.com/digitalinnovationone/dio-agent)

## O que implementei

A skill orienta o mentor a começar pelo cenário. Ele deve entender qual sistema está sendo analisado, em que ambiente ele roda e qual problema foi observado. A partir disso, explica a vulnerabilidade, avalia impacto e probabilidade e justifica a severidade. Depois, apresenta medidas de correção e verifica o que o estudante entendeu.

| Arquivo | O que fiz |
| --- | --- |
| [`skills/vulnerability-analysis/SKILL.MD`](skills/vulnerability-analysis/SKILL.MD) | Criei o roteiro de análise defensiva, com `name`, `description`, etapas e formato de resposta. |
| [`skills/vulnerability-analysis/README.MD`](skills/vulnerability-analysis/README.MD) | Documentei o objetivo da skill e o fluxo de análise. |
| [`agent/knowledge/security-basics.md`](agent/knowledge/security-basics.md) | Registrei os conceitos de vulnerabilidade, ameaça e risco, a tríade de confidencialidade, integridade e disponibilidade e boas práticas de proteção. |
| [`agent/persona.md`](agent/persona.md) | Acrescentei a especialização em segurança, com foco em ensinar conceitos, fazer perguntas de contexto e orientar práticas defensivas. |
| [`AGENTS.md`](AGENTS.md) | Defini quando o agente deve abrir a skill e em quais situações deve consultar a base de conhecimento. |
| [`agent/app.py`](agent/app.py) | Mantive o exemplo didático de login em SQLite com a consulta parametrizada. |

## Exercício de revisão de código

Usei um exemplo de login em SQLite para estudar SQL Injection. Na versão inicial do exercício, a consulta era montada juntando o texto digitado pelo usuário com o comando SQL. Na versão do projeto, `cursor.execute()` recebe a consulta com marcadores `?` e os valores separadamente. Assim, os valores do login são tratados como dados. A revisão do arquivo confirmou que a consulta foi parametrizada.

## Como executar no Hermes

1. Instale e configure o Hermes. [Documentação do Hermes](https://hermesagent.com/docs/)
2. Abra a pasta deste repositório no VS Code. No terminal integrado, confirme que você está na pasta que contém `AGENTS.md`.
3. Inicie o Hermes e abra uma nova conversa.

```powershell
hermes
```

Se o PowerShell não reconhecer `hermes` e você tiver usado a instalação padrão do Windows, rode o executável pelo caminho completo:

```powershell
& "$env:LOCALAPPDATA\hermes\bin\hermes.exe"
```

Para testar a especialização, faça uma pergunta de segurança sem pedir pela skill pelo nome. Usei este cenário de laboratório:

> Tenho um servidor Ubuntu exposto à internet. Quero aprender a avaliar os riscos de segurança e revisar a configuração dele. Por onde começo?

## Melhoria escolhida e validação

Minha melhoria foi deixar a ativação da skill automática. Nos primeiros testes, o Hermes respondeu à pergunta sobre o Ubuntu sem abrir os arquivos. Corrigi o nome da pasta da skill e passei a indicar no `AGENTS.md` as situações em que o mentor deve ler o roteiro antes de responder.

No novo teste, confirmei pelo histórico de ferramentas que o Hermes abriu com sucesso `SKILL.MD`, `security-basics.md` e `persona.md`. O teste verificou o uso desses arquivos em uma conversa sobre o cenário de laboratório.

## Conclusão

Aprendi como especializar um agente usando instruções em Markdown e como verificar se ele realmente consultou os arquivos esperados. Também pratiquei a revisão de uma consulta SQL e entendi como perguntas de contexto ajudam a avaliar a prioridade de um risco antes de sugerir uma correção.
