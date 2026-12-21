# DIO

# dio-agent-seguranca

Projeto do desafio da DIO em que evoluí o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) para ajudar na análise de vulnerabilidades. Em vez de responder direto, o agente pergunta o contexto, avalia impacto, probabilidade e severidade e só depois sugere a correção.

Nenhum modelo foi treinado. Tudo o que o agente sabe sobre o assunto está escrito em arquivos Markdown dentro do projeto.

## Por que análise de vulnerabilidades

Uma resposta de segurança sem contexto costuma ser ruim. A mesma falha pode ser grave num servidor exposto na internet e quase irrelevante num laboratório isolado. Queria um agente que fizesse a pergunta certa antes de dar qualquer resposta, do jeito que um profissional faria.

## O que foi criado ou alterado

Arquivos novos:

- `skills/vulnerability-analysis/SKILL.md`: o roteiro que o agente segue. Tem seis etapas: entender o contexto, confirmar o escopo, identificar a falha, avaliar o risco, orientar a correção e validar.
- `skills/vulnerability-analysis/README.md`: explica a skill para quem for ler o projeto.
- `agent/knowledge/security-basics.md`: conceitos de segurança que o agente consulta (vulnerabilidade, ameaça, risco, tríade CIA, princípios e boas práticas).
- `exemplos/app_vulneravel.py`: login com SQL montado por concatenação, usado só para teste em laboratório.
- `exemplos/app_corrigido.py`: o mesmo login com consulta parametrizada.

Arquivos alterados:

- `agent/persona.md`: acrescentei um trecho para o agente assumir a postura de mentor de segurança.
- `AGENTS.md`: acrescentei a skill na tabela de skills, com a indicação de quando usá-la.

## Como rodar

1. Instale o Hermes seguindo a documentação indicada no README do repositório base.
2. Abra o terminal dentro da pasta do projeto (usei o terminal do VS Code).
3. Rode:

```bash
hermes
```

O terminal precisa estar aberto na pasta do projeto. Se for aberto em outro lugar, o agente não encontra os arquivos.

## Como testar

1. Envie o `exemplos/app_vulneravel.py` e peça uma análise como especialista em AppSec, com a técnica do MITRE ATT&CK e uma versão corrigida do código.
2. Troque pela consulta parametrizada (`exemplos/app_corrigido.py`) e peça uma nova análise para confirmar a correção.
3. Descreva um servidor Ubuntu de laboratório exposto na internet e veja se o agente pergunta o contexto antes de sugerir comandos.

## Melhoria que escolhi

Fiz a análise sair sempre no mesmo formato: resumo, contexto, vulnerabilidade, classificação, risco (impacto, probabilidade e severidade), correção, como validar e pontos em aberto. Com isso dá para comparar casos diferentes lado a lado.

## Estrutura

```
.
├── AGENTS.md
├── README.md
├── agent/
│   ├── persona.md
│   └── knowledge/
│       └── security-basics.md
├── skills/
│   └── vulnerability-analysis/
│       ├── SKILL.md
│       └── README.md
└── exemplos/
    ├── app_vulneravel.py
    └── app_corrigido.py
```

## Aviso

Os testes foram feitos só com código meu e servidores de laboratório. O `app_vulneravel.py` é vulnerável de propósito e não deve ser usado em nenhum sistema real. O agente também não é um substituto para um pentest ou uma auditoria profissional.
