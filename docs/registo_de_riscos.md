# 3. Registo de Riscos do Projeto
## Sistema de Reserva de Salas da Faculdade

> **Revisão para a E2:** de acordo com o feedback da E1 (issue #9), foram retirados os riscos sobre a integração com o ERP académico e sobre um assistente de agendamento por IA, que não fazem parte da visão. Foram acrescentados riscos ligados ao uso de IA no desenvolvimento (passam a ser três: R-04, R-05 e R-06), e cada risco tem como responsável um elemento do grupo. Os riscos estão ligados aos requisitos da E2 (`requisitos.md`).

---

## 3.1 Escalas de avaliação

| Valor | Probabilidade | Impacto |
|:---:|---|---|
| **1 — Baixa/Baixo** | Improvável durante o semestre | Atraso pequeno, sem afetar os casos de uso *Must* |
| **2 — Média/Moderado** | Plausível | Uma funcionalidade fica degradada ou um Sprint atrasa |
| **3 — Alta/Alto** | Provável se nada for feito | Um caso de uso *Must* falha (ex.: reservas duplicadas) ou a entrega fica em risco |

**Nível = Probabilidade × Impacto:** 1–2 Baixo · 3–4 Moderado · 6–9 Alto.

**Estratégias:** Evitar (eliminar a causa) · Mitigar (reduzir probabilidade ou impacto) · Aceitar (com plano de contingência).

---

## 3.2 Matriz resumo

| ID | Risco | Categoria | P | I | Nível | Estratégia | Responsável | Requisitos ligados |
|:---|:---|:---|:---:|:---:|:---:|:---:|:---|:---|
| **R-01** | Reservas duplicadas por pedidos simultâneos | Técnico | 2 | 3 | **Alto (6)** | Evitar | Gabriel | RNF01, RNF02 |
| **R-02** | Regras de prioridade e limites contestados ou alterados a meio do projeto | Negócio / Stakeholders | 3 | 2 | **Alto (6)** | Mitigar | Daniel | RN01–RN06, RNF09 |
| **R-03** | Alunos sentem-se sempre preteridos e deixam de usar o sistema | Stakeholders | 2 | 2 | **Moderado (4)** | Mitigar | Daniel | RF08 CA4, RF09 |
| **R-04** | Código gerado por IA trata mal os casos de fronteira da sobreposição de horários | IA no desenvolvimento | 3 | 3 | **Alto (9)** | Mitigar | Matheus | RF06, RF08, RNF06 |
| **R-05** | Código gerado por IA com falhas de segurança (permissões, injeção de SQL) | IA no desenvolvimento | 2 | 3 | **Alto (6)** | Mitigar | Miguel | RNF04, RNF05 |
| **R-06** | Testes gerados por IA escritos à medida do código, que passam mesmo com o código errado | IA no desenvolvimento | 3 | 2 | **Alto (6)** | Mitigar | Matheus | RNF06 |
| **R-07** | Pesquisa de salas lenta com muitas reservas | Técnico / Desempenho | 1 | 2 | **Baixo (2)** | Aceitar | Gabriel | RNF03 |
| **R-08** | Atraso na entrega por falta de disponibilidade da equipa | Organizacional | 2 | 3 | **Alto (6)** | Mitigar | Miguel | Todos (prioridade MoSCoW) |

---

## 3.3 Fichas de risco

### R-01 — Reservas duplicadas por pedidos simultâneos
- **Descrição:** dois utilizadores reservam a mesma sala para o mesmo horário quase ao mesmo tempo. Se as duas verificações de disponibilidade correrem antes das duas gravações, ficam duas reservas *Confirmadas* sobrepostas.
- **Ações preventivas:** a verificação e a gravação da reserva são feitas numa única transação com bloqueio na base de dados; teste automático com 10 pedidos em paralelo (RNF01 CA1).
- **Contingência:** se for detetada uma duplicação, mantém-se a reserva mais antiga e é criada uma notificação para o outro utilizador.
- **Responsável:** Gabriel

### R-02 — Regras de prioridade e limites contestados ou alterados
- **Descrição:** os valores das regras (limite de 3 reservas, 2 horas de antecedência, prioridade docente) são uma proposta do grupo. A Direção (S2) ou os Serviços Académicos (S1) podem pedir outros valores depois de o código estar feito.
- **Ações preventivas:** regras isoladas num ficheiro de configuração (RNF09); validação dos valores na primeira Sprint Review com um representante de S1.
- **Contingência:** alterar os valores de configuração; mudanças de regra (não só de valor) entram no backlog para o Sprint seguinte, nunca a meio de um Sprint.
- **Responsável:** Daniel

### R-03 — Alunos sentem-se preteridos
- **Descrição:** os alunos (S4) perdem reservas para docentes sem aviso suficiente e deixam de confiar no sistema.
- **Ações preventivas:** um docente não se pode sobrepor a reservas que começam em menos de 2 horas (RN06); o aluno recebe sempre uma notificação com a opção "Procurar alternativa" (RF09).
- **Contingência:** usar o histórico de cancelamentos (RF13) para medir quantas reservas de alunos são canceladas e propor a S2 salas ou horários só para estudo.
- **Responsável:** Daniel

### R-04 — Código gerado por IA trata mal a sobreposição de horários
- **Descrição:** a IA gera uma verificação de sobreposição que parece correta mas falha em casos de fronteira: considera reservas consecutivas (10:00–11:00 e 11:00–12:00) como sobrepostas, ou não deteta uma reserva contida noutra. É a lógica central do sistema.
- **Ações preventivas:** os testes dos casos de fronteira (RNF06 CA2) são escritos por um elemento do grupo **antes** de pedir o código à IA (TDD); a regra de sobreposição está escrita no glossário dos requisitos.
- **Contingência:** se um caso falhar depois da integração, é escrito primeiro um teste que reproduz o erro e só depois é corrigido o código.
- **Responsável:** Matheus

### R-05 — Código gerado por IA com falhas de segurança
- **Descrição:** a IA gera rotas que só escondem botões na interface mas não verificam o perfil no servidor, ou consultas à base de dados montadas com concatenação de texto.
- **Ações preventivas:** revisão obrigatória de cada pull request por outro elemento; testes de permissões para cada caso de RNF04; uso exclusivo de consultas parametrizadas ou do ORM.
- **Contingência:** antes de cada entrega, rever todas as rotas com uma checklist de permissões.
- **Responsável:** Miguel

### R-06 — Testes gerados por IA à medida do código
- **Descrição:** quando se pede à IA o código e os testes ao mesmo tempo, os testes tendem a confirmar o que o código faz e não o que a regra diz. A cobertura parece alta (RNF06 CA1) mas os erros não são detetados.
- **Ações preventivas:** os testes de aceitação partem dos critérios de aceitação dos requisitos, não do código; quem escreve o teste não é quem gerou o código; de vez em quando, introduzir um erro de propósito no código e confirmar que pelo menos um teste falha.
- **Contingência:** se um erro chegar à `main` sem nenhum teste falhar, rever os testes desse módulo.
- **Responsável:** Matheus

### R-07 — Pesquisa de salas lenta
- **Descrição:** com muitas reservas, a pesquisa (RF05) pode ficar lenta. A probabilidade é baixa porque o número de salas e de reservas de uma faculdade é pequeno.
- **Ações preventivas:** índice na tabela de reservas por sala e data; medir com os dados de teste de RNF03.
- **Contingência:** otimizar a consulta de disponibilidade se RNF03 falhar.
- **Responsável:** Gabriel

### R-08 — Atraso por falta de disponibilidade da equipa
- **Descrição:** a equipa tem outras disciplinas e avaliações; um elemento pode ficar indisponível perto de uma entrega.
- **Ações preventivas:** prioridade MoSCoW (os *Must* primeiro); trabalho dividido em pull requests pequenos; nenhum módulo conhecido só por uma pessoa.
- **Contingência:** adiar UC06 e UC07 (*Should* e *Could*) e manter UC01 a UC05 a funcionar.
- **Responsável:** Miguel
