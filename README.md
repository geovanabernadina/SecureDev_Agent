# SecureDev_Agent
ai-agent hermes cybersecurity secure-coding code-review vulnerability-analysis python devsecops

# SecureDev Agent

Uma especialização do DIO Agent para apoiar estudos de programação segura (AppSec). O agente ajuda a entender código, identificar vulnerabilidades, avaliar riscos e propor correções com validação.

## Objetivo

Este projeto parte da estrutura conceitual do [DIO Agent](https://github.com/digitalinnovationone/dio-agent) e acrescenta uma especialização em segurança de aplicações. A configuração é feita por arquivos Markdown: o `AGENTS.md` orienta o agente, `agent/persona.md` define sua postura, `agent/knowledge/` reúne conceitos e `skills/` descreve os processos de trabalho.

O Hermes é usado como harness (ambiente em que a conversa com o agente acontece). Não há treinamento de modelo nem integração por API neste projeto: o comportamento é orientado pelos arquivos que o harness lê.

## O que foi criado ou adaptado

- `skills/vulnerability-analysis/SKILL.md`: roteiro de análise de vulnerabilidades, da coleta de contexto à validação.
- `skills/vulnerability-analysis/README.md`: explicação da skill para pessoas.
- `agent/knowledge/security-basics.md`: conceitos de segurança, risco, CIA, OWASP e MITRE ATT&CK.
- `agent/persona.md`: persona com postura didática e defensiva.
- `AGENTS.md`: instruções principais e registro das skills.
- `lab/`: aplicação local de demonstração de SQL Injection, versão corrigida e testes.

## Estrutura

```text
securedev-agent/
├── AGENTS.md
├── CLAUDE.md
├── README.md
├── agent/
│   ├── persona.md
│   └── knowledge/
│       └── security-basics.md
├── skills/
│   ├── README.md
│   ├── explain-concept/SKILL.md
│   ├── web-search/SKILL.md
│   ├── unblock-challenge/SKILL.md
│   ├── study-plan/SKILL.md
│   └── vulnerability-analysis/
│       ├── SKILL.md
│       └── README.md
└── lab/
    ├── README.md
    ├── app_vulnerable.py
    ├── app_fixed.py
    └── test_sql_injection.py
```

## Como usar com Hermes

1. Instale e configure o Hermes conforme a documentação oficial do projeto Hermes que você estiver usando.
2. Baixe ou extraia este repositório.
3. Abra a pasta `securedev-agent` no VS Code.
4. Abra o terminal integrado nessa pasta. Confirme que o terminal está no diretório que contém `AGENTS.md`.
5. Inicie o Hermes pelo comando indicado na documentação da sua instalação.
6. Peça uma análise de um arquivo do projeto. O harness deve usar o `AGENTS.md` e as instruções disponíveis no diretório.

> O comando de inicialização pode variar conforme a versão e a instalação do Hermes. Não foi incluído um comando presumido para evitar instruções incompatíveis.

## Como testar o laboratório

O laboratório usa apenas SQLite em memória e dados fictícios. Não acessa rede, banco externo ou sistemas de terceiros.

Requisitos: Python 3.10 ou superior.

Na pasta `lab`, execute:

```bash
python app_vulnerable.py
```

Use `admin' --` como usuário e qualquer senha para observar o comportamento inseguro no exemplo local. Depois teste a versão corrigida:

```bash
python app_fixed.py
```

Na versão corrigida, a mesma entrada não autentica. Para executar os testes automatizados:

```bash
python -m unittest -v
```

Execute os comandos dentro da pasta `lab`.

## Exemplos de conversa com o agente

**Analisar um arquivo**

> Analise `lab/app_vulnerable.py` como uma revisão defensiva de AppSec. Explique a causa da falha, o impacto, a probabilidade, a severidade e uma correção. Não execute comandos nem altere arquivos sem me perguntar.

**Validar a correção**

> Compare `lab/app_vulnerable.py` com `lab/app_fixed.py`. Verifique se a consulta parametrizada remove a causa do SQL Injection e indique o que os testes demonstram.

**Cenário de infraestrutura**

> Quero avaliar a segurança de um servidor Ubuntu de laboratório. Antes de sugerir comandos, pergunte qual é o objetivo, se o servidor é meu ou tenho autorização, qual serviço está exposto e quais são os limites do teste. Não faça varreduras.

## Melhoria escolhida

Além do roteiro de análise, foi incluído um laboratório reproduzível com uma versão vulnerável, uma versão corrigida e testes automatizados. Assim, a análise não fica apenas na explicação: é possível comparar o comportamento antes e depois da correção.

## Limites

- O agente não substitui uma auditoria profissional nem garante ausência de vulnerabilidades.
- A classificação de risco depende do contexto e deve indicar incertezas.
- O agente deve atuar apenas em sistemas próprios ou com autorização explícita.
- Não deve executar exploração, varreduras, alterações ou comandos com efeitos colaterais sem autorização.
- Referências MITRE ATT&CK devem ser usadas somente quando houver correspondência real; não se deve inventar uma técnica.

## Referências

- [DIO Agent — repositório base](https://github.com/digitalinnovationone/dio-agent)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [Hermes — documentação](https://github.com/NousResearch/hermes-agent)

