# 3. Registo de Riscos do Projeto
## Sistema de Reserva de Salas da Faculdade

> **Revisao para a E2:** de acordo com o feedback da E1 (issue #9), foram retirados os riscos sobre a integracao com o ERP academico e sobre um assistente de agendamento por IA, que nao fazem parte da visao. Foram acrescentados riscos ligados ao uso de IA no desenvolvimento (passam a ser tres: R-04, R-05 e R-06), e cada risco tem como responsavel um elemento do grupo. Os riscos estao ligados aos requisitos da E2 (`requisitos.md`).

---

## 3.1 Escalas de avaliacao

| Valor | Probabilidade | Impacto |
|:---:|---|---|
| **1 — Baixa/Baixo** | Improvavel durante o semestre | Atraso pequeno, sem afetar os casos de uso *Must* |
| **2 — Media/Moderado** | Plausivel | Uma funcionalidade fica degradada ou um Sprint atrasa |
| **3 — Alta/Alto** | Provavel se nada for feito | Um caso de uso *Must* falha (ex.: reservas duplicadas) ou a entrega fica em risco |

**Nivel = Probabilidade x Impacto:** 1–2 Baixo · 3–4 Moderado · 6–9 Alto.

**Estratégias:** Evitar (eliminar a causa) · Mitigar (reduzir probabilidade ou impacto) · Aceitar (com plano de contingencia).

---

## 3.2 Matriz resumo

| ID | Risco | Categoria | P | I | Nivel | Estrategia | Responsavel | Requisitos ligados |
|:---|:---|:---|:---:|:---:|:---:|:---:|:---|:---|
| **R-01** | Reservas duplicadas por pedidos simultaneos | Tecnico | 2 | 3 | **Alto (6)** | Evitar | Gabriel | RNF01, RNF02 |
| **R-02** | Regras de prioridade e limites contestados ou alterados a meio do projeto | Negocio / Stakeholders | 3 | 2 | **Alto (6)** | Mitigar | Daniel | RN01–RN06, RNF09 |
| **R-03** | Alunos sentem-se sempre preteridos e deixam de usar o sistema | Stakeholders | 2 | 2 | **Moderado (4)** | Mitigar | Daniel | RF08 CA4, RF09 |
| **R-04** | Codigo gerado por IA trata mal os casos de fronteira da sobreposição de horarios | IA no desenvolvimento | 3 | 3 | **Alto (9)** | Mitigar | Matheus | RF06, RF08, RNF06 |
| **R-05** | Codigo gerado por IA com falhas de seguranca (permissoes, injecao de SQL) | IA no desenvolvimento | 2 | 3 | **Alto (6)** | Mitigar | Miguel | RNF04, RNF05 |
| **R-06** | Testes gerados por IA escritos a medida do codigo, que passam mesmo com o codigo errado | IA no desenvolvimento | 3 | 2 | **Alto (6)** | Mitigar | Matheus | RNF06 |
| **R-07** | Pesquisa de salas lenta com muitas reservas | Tecnico / Desempenho | 1 | 2 | **Baixo (2)** | Aceitar | Gabriel | RNF03 |
| **R-08** | Atraso na entrega por falta de disponibilidade da equipa | Organizacional | 2 | 3 | **Alto (6)** | Mitigar | Miguel | Todos (prioridade MoSCoW) |

---

## 3.3 Fichas de risco

### R-01 — Reservas duplicadas por pedidos simultaneos
- **Descricao:** dois utilizadores reservam a mesma sala para o mesmo horario quase ao mesmo tempo. Se as duas verificacoes de disponibilidade correrem antes das duas gravacoes, ficam duas reservas *Confirmadas* sobrepostas.
- **Acoes preventivas:** a verificacao e a gravacao da reserva sao feitas numa unica transacao com bloqueio na base de dados; teste automatico com 10 pedidos em paralelo (RNF01 CA1).
- **Contingencia:** se for detetada uma duplicacao, mantem-se a reserva mais antiga e e criada uma notificacao para o outro utilizador.
- **Responsavel:** Gabriel

### R-02 — Regras de prioridade e limites contestados ou alterados
- **Descricao:** os valores das regras (limite de 3 reservas, 2 horas de antecedencia, prioridade docente) sao uma proposta do grupo. A Direcao (S2) ou os Serviços Academicos (S1) podem pedir outros valores depois de o codigo estar feito.
- **Acoes preventivas:** regras isoladas num ficheiro de configuracao (RNF09); validacao dos valores na primeira Sprint Review com um representante de S1.
- **Contingencia:** alterar os valores de configuracao; mudanças de regra (não so de valor) entram no backlog para o Sprint seguinte, nunca a meio de um Sprint.
- **Responsavel:** Daniel

### R-03 — Alunos sentem-se preteridos
- **Descricao:** os alunos (S4) perdem reservas para docentes sem aviso suficiente e deixam de confiar no sistema.
- **Acoes preventivas:** um docente nao se pode sobrepor a reservas que começam em menos de 2 horas (RN06); o aluno recebe sempre uma notificacao com a opcao "Procurar alternativa" (RF09).
- **Contingencia:** usar o historico de cancelamentos (RF13) para medir quantas reservas de alunos são canceladas e propor a S2 salas ou horarios só para estudo.
- **Responsavel:** Daniel

### R-04 — Codigo gerado por IA trata mal a sobreposição de horarios
- **Descricao:** a IA gera uma verificacao de sobreposição que parece correta mas falha em casos de fronteira: considera reservas consecutivas (10:00–11:00 e 11:00–12:00) como sobrepostas, ou nao deteta uma reserva contida noutra. É a logica central do sistema.
- **Acoes preventivas:** os testes dos casos de fronteira (RNF06 CA2) sao escritos por um elemento do grupo **antes** de pedir o codigo a IA (TDD); a regra de sobreposição esta escrita no glossario dos requisitos.
- **Contingencia:** se um caso falhar depois da integracao, é escrito primeiro um teste que reproduz o erro e so depois é corrigido o codigo.
- **Responsavel:** Matheus

### R-05 — Codigo gerado por IA com falhas de seguranca
- **Descricao:** a IA gera rotas que so escondem botoes na interface mas nao verificam o perfil no servidor, ou consultas a base de dados montadas com concatenacao de texto.
- **Acoes preventivas:** revisao obrigatoria de cada pull request por outro elemento; testes de permissoes para cada caso de RNF04; uso exclusivo de consultas parametrizadas ou do ORM.
- **Contingencia:** antes de cada entrega, rever todas as rotas com uma checklist de permissoes.
- **Responsavel:** Miguel

### R-06 — Testes gerados por IA a medida do codigo
- **Descricao:** quando se pede a IA o codigo e os testes ao mesmo tempo, os testes tendem a confirmar o que o codigo faz e nao o que a regra diz. A cobertura parece alta (RNF06 CA1) mas os erros nao sao detetados.
- **Acoes preventivas:** os testes de aceitacao partem dos criterios de aceitacao dos requisitos, nao do codigo; quem escreve o teste nao é quem gerou o codigo; de vez em quando, introduzir um erro de propósito no codigo e confirmar que pelo menos um teste falha.
- **Contingencia:** se um erro chegar a `main` sem nenhum teste falhar, rever os testes desse modulo.
- **Responsavel:** Matheus

### R-07 — Pesquisa de salas lenta
- **Descricao:** com muitas reservas, a pesquisa (RF05) pode ficar lenta. A probabilidade é baixa porque o numero de salas e de reservas de uma faculdade é pequeno.
- **Acoes preventivas:** indice na tabela de reservas por sala e data; medir com os dados de teste de RNF03.
- **Contingencia:** otimizar a consulta de disponibilidade se RNF03 falhar.
- **Responsavel:** Gabriel

### R-08 — Atraso por falta de disponibilidade da equipa
- **Descricao:** a equipa tem outras disciplinas e avaliacoes; um elemento pode ficar indisponivel perto de uma entrega.
- **Acoes preventivas:** prioridade MoSCoW (os *Must* primeiro); trabalho dividido em pull requests pequenos; nenhum modulo conhecido só por uma pessoa.
- **Contingencia:** adiar UC06 e UC07 (*Should* e *Could*) e manter UC01 a UC05 a funcionar.
- **Responsavel:** Miguel
