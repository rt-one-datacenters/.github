# Como o time trabalha

Regras do time de dev da RT-One para tasks, sprints e PRs. Valem para todos os repositórios da org `rt-one-datacenters`, a não ser que o repo tenha um CONTRIBUTING próprio.

O quadro é o [RT-Tasks](https://github.com/orgs/rt-one-datacenters/projects/4). Sprints de 14 dias, campo **Sprint**.

## 1. Fluxo das tasks

```
Backlog → To do → In progress → In review → Done
                      ↓
                  Bloqueado
```

| Status | Quer dizer |
|---|---|
| **Backlog** | Ideia ou pedido que ainda não entrou numa sprint. |
| **To do** | Pronta para começar (ver "Pronta para começar") e na sprint atual. **Sem responsável.** |
| **In progress** | Alguém puxou e está fazendo. |
| **Bloqueado** | Parou por algo fora do controle de quem faz. Escrever o motivo num comentário. |
| **In review** | PR aberto esperando revisão, ou entrega esperando decisão de alguém. |
| **Done** | Mergeado e, quando fizer sentido, em produção. |
| **Canceled** | Não vai ser feita. Escrever o porquê num comentário. |

## 2. Limite de trabalho em andamento (WIP)

- **No máximo 1 task em In progress por pessoa.**
- **No máximo 1 task atribuída em To do por pessoa**, que é a próxima que você vai pegar.
- Exceção: **hotfix e incidente do plantão** furam o limite. Resolve o incidente e volta.
- Task em **Bloqueado** não conta no limite. Mas o bloqueio tem que ser falado no daily, e se ninguém resolver em **2 dias úteis**, quem lidera o time precisa saber.

## 3. Como pegar a próxima task

1. **Antes de puxar algo novo, veja se tem PR esperando revisão sua.** Revisar vem primeiro. Terminar o que já foi começado vale mais que começar outra coisa.
2. Pegue a **task de cima** da coluna To do (a ordem da coluna é a prioridade, P0 antes de P1 e de P2).
3. Pode pular uma task se ela pede um conhecimento que você não tem, mas avise no canal do time.
4. Atribua a task a você e mova para **In progress** no mesmo momento.

Em geral ninguém atribui task a outra pessoa. A exceção é a task que só uma pessoa sabe fazer: aí ela é combinada no planejamento.

## 4. Pronta para começar (Definition of Ready)

Uma task só entra em **To do** quando tem:

- [ ] **Título** com o tipo: `[FEAT]`, `[BUG]`, `[TASK]`, `[INFRA]`, `[DOCS]`, `[DEV]` ou `[ESTUDOS]`
- [ ] **Contexto**: por que a task existe
- [ ] **Critérios de aceite** em checklist: como sabemos que terminou
- [ ] **Size** preenchido no quadro
- [ ] **Priority** preenchido no quadro
- [ ] **Milestone**, ou a milestone `Contínuo` para manutenção e rotina
- [ ] **Sprint** = a sprint atual

### Tamanho (campo Size)

| Size | Esforço | Regra |
|---|---|---|
| XS | até 2 h | |
| S | até meio dia | |
| M | até 1 dia | |
| L | 2 a 3 dias | Quebrar em sub-issues sempre que der |
| XL | mais de 3 dias | **Não entra em To do.** Vira issue-mãe com sub-issues |

### Prioridade (campo Priority)

- **P0**: urgente, cliente ou produção afetados. Passa na frente de tudo.
- **P1**: compromisso da sprint.
- **P2**: bom ter. Entra se sobrar tempo.

## 5. Milestones e sprints

- **Sprint** = o período: o que fazemos nestas 2 semanas.
- **Milestone** = um objetivo de entrega, por exemplo "Mango Doc: atendimento ao cliente". Pode durar várias sprints e termina quando o objetivo é cumprido, não numa data.
- **Data só quando existe compromisso de fora**: cliente, parceiro, evento ou pedido explícito da diretoria. Nos outros casos a milestone fica sem data, e o ritmo vem da sprint.
- A ordem das milestones é a prioridade e é revista em toda planning.
- Toda task tem milestone. Manutenção e rotina vão em `Contínuo`.
- No máximo **3 a 5 milestones abertas por vez**. Mais que isso é sinal de foco espalhado.

## 6. Branches, commits e PRs

- Branch com o número da issue: `feat/123-avisos-email`, `fix/77-deps-vitest`.
- O PR diz `Closes #123` para a issue fechar no merge e o card ir para Done.
- PR pequeno: se passa de umas 400 linhas, provavelmente dava para quebrar.
- **Pelo menos 1 aprovação** antes do merge. Ninguém aprova o próprio PR.
- Ao abrir o PR, a task vai para **In review**.

## 7. Feito (Definition of Done)

- [ ] Critérios de aceite atendidos
- [ ] PR revisado, aprovado e mergeado
- [ ] Testes passando (quando o repo tem testes)
- [ ] Deploy feito, quando faz sentido
- [ ] README ou documentação atualizados, se algo mudou para quem usa
- [ ] Horas lançadas no Clockify

## 8. Rituais

- **Planning** (início da sprint, até 30 min): ordenar o To do e puxar só o que cabe, olhando o que fechamos nas sprints anteriores.
- **Daily** (assíncrono ou na call das 14h15): o que fiz, o que vou puxar, o que está bloqueado.
- **Review e retro** (fim da sprint, até 30 min): o que entregamos e o que mudar nestas regras.

## 9. Quem está chegando

- Primeiras tasks com a label `good first issue`.
- Um padrinho no time na primeira semana, para tirar dúvidas e revisar os primeiros PRs.
- Ler este arquivo e o README do repo antes da primeira task.
