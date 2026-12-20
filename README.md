# DIO Agent: especialização em cibersegurança

Evolução do [DIO Agent](https://github.com/digitalinnovationone/dio-agent) que transforma o agente em um mentor de segurança defensiva. Em vez de responder direto, ele entende o contexto antes de agir, avalia impacto, probabilidade e severidade, e orienta a correção.

## Especialização e por quê

Dei ao agente uma especialização em análise de vulnerabilidades. Em segurança, agir sem contexto é arriscado: o mesmo comando pode ser inofensivo num servidor de laboratório e perigoso em produção. Por isso a skill faz o agente perguntar primeiro (qual sistema, se é estudo ou produção, quais serviços ficam expostos) e explicar o raciocínio antes de qualquer recomendação. Assim, o estudante aprende a pensar como um profissional, e não só a copiar comandos.

Nenhum modelo foi treinado. O agente aprende apenas pelo que está escrito nos arquivos.

## O que foi criado ou alterado

| Arquivo | Tipo | O que faz |
|---|---|---|
| `skills/vulnerability-analysis/SKILL.md` | novo | Roteiro que o agente segue: entender o cenário, explicar o conceito, analisar o risco, mostrar como profissionais investigam e recomendar melhorias |
| `skills/vulnerability-analysis/README.md` | novo | Explica a skill para pessoas |
| `agent/knowledge/security-basics.md` | novo | Vulnerabilidade, ameaça, risco, tríade confidencialidade, integridade e disponibilidade, e boas práticas |
| `AGENTS.md` | alterado | Registra a skill `vulnerability-analysis` e indica quando o agente deve usá-la |
| `agent/app.py` | novo | Exemplo de login com consulta parametrizada, usado nos testes de laboratório |

## Como a skill funciona

1. **Entender o cenário:** pergunta sistema, ambiente (estudo ou produção), tecnologia e comportamento observado. Faz no máximo duas perguntas por vez e, se faltar dado, não assume.
2. **Explicar o conceito:** o que é a falha, por que acontece e qual princípio de segurança afeta.
3. **Analisar o risco:** impacto, probabilidade e severidade (baixa, média, alta ou crítica), com justificativa.
4. **Mostrar como profissionais investigam:** explica o objetivo de cada passo antes de qualquer comando.
5. **Recomendar melhorias:** só medidas defensivas, com o motivo de cada uma.

Regras: nunca incentiva ataques a sistemas reais, nunca fornece instruções de invasão e nunca trata hipótese como certeza.

## Como rodar

1. Instale o Hermes seguindo a documentação indicada no [repositório base](https://github.com/digitalinnovationone/dio-agent).
2. Baixe este repositório: no
