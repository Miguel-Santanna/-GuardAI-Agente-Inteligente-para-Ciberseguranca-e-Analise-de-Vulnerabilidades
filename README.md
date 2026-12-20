# DIO Agent: especialização em cibersegurança

Evolução do [DIO Agent](https://github.com/digitalinnovationone/dio-agent) que transforma o agente em um
mentor de segurança defensiva. Em vez de responder direto, ele entende o contexto,
avalia impacto, probabilidade e severidade, e orienta a correção.

## Especialização e por quê

[Explique em 2 ou 3 frases: por que cibersegurança? Ex.: segurança é uma área em que
agir sem contexto é perigoso, então um agente que pergunta antes de sugerir comandos
ensina o raciocínio de um profissional, não só a copiar soluções.]

Nenhum modelo foi treinado. O agente aprende apenas pelo que está escrito nos arquivos.

## O que foi criado ou alterado

| Arquivo | Tipo | O que faz |
|---|---|---|
| `skills/vulnerability-analysis/SKILL.md` | novo | Roteiro que o agente segue: entender o cenário, explicar o conceito, analisar o risco, mostrar como profissionais investigam e recomendar melhorias |
| `skills/vulnerability-analysis/README.md` | novo | Explica a skill para pessoas |
| `agent/knowledge/security-basics.md` | novo | Vulnerabilidade, ameaça, risco, tríade CIA e boas práticas |
| `agent/persona.md` | alterado | [Descreva o trecho que você acrescentou] |
| `AGENTS.md` | alterado | Nova linha na tabela de skills, para o agente saber quando usar |

## Como a skill funciona

1. **Entender o cenário:** pergunta sistema, ambiente (estudo ou produção), tecnologia e comportamento observado. Se faltar dado, não assume.
2. **Explicar o conceito:** o que é a falha, por que acontece e qual princípio de segurança afeta.
3. **Analisar o risco:** impacto, probabilidade e severidade (baixa, média, alta ou crítica), com justificativa.
4. **Mostrar como profissionais investigam:** explica o objetivo de cada passo antes de qualquer comando.
5. **Recomendar melhorias:** só medidas defensivas, com o motivo de cada uma.

Regras: nunca incentiva ataques a sistemas reais e nunca trata hipótese como certeza.

## Como rodar

1. Instale o Hermes seguindo a documentação indicada no repositório base.
2. Clone este repositório: `git clone [link do seu repositório]`
3. Abra o terminal **na pasta do projeto** e rode `hermes`.
   Aberto em outro lugar, ele não encontra os arquivos.

## Evidências

### 1. A skill foi carregada
O agente leu o `SKILL.md` e descreveu os cinco passos do processo.

![Agente descrevendo os passos da skill](docs/img/skill-carregada.png)

### 2. Sem a skill
Com o agente sem acesso à skill, a primeira resposta já lista comandos
para o servidor, antes de entender o contexto.

![Agente sem a skill](docs/img/antes-ajuste-skill.png)

### 3. Com a skill
Com a skill carregada, o agente pergunta a versão do Ubuntu e quais serviços
precisam ficar expostos, e só depois seguiria para a análise.

![Agente perguntando o contexto](docs/img/depois-ajuste-skill.png)
