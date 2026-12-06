# 6. Requisitos do Sistema

**Projeto:** Reserva de salas da Faculdade
**Entrega:** E2 — Requisitos e modelação (ficheiro: `docs/requisitos.md`)

Os requisitos partem da visão do sistema (`visao_do_sistema.md`) e do Product Backlog da E1 (`product_backlog.md`, US01 a US07) e respeitam as exclusões de âmbito definidas na visão (ponto 1.3). Cada requisito tem um identificador único e critérios de aceitação (CA) verificáveis, escritos para poderem ser transformados diretamente em testes de aceitação.

---

## 6.1 Glossário

| Termo | Definição |
|---|---|
| **Intervalo** | Par (data, hora de início, hora de fim) com início < fim. |
| **Sobreposição** | Duas reservas da mesma sala sobrepõem-se se `inícioA < fimB` **e** `inícioB < fimA`. Reservas consecutivas (ex.: 10:00–11:00 e 11:00–12:00) **não** se sobrepõem. |
| **Reserva ativa** | Reserva no estado *Confirmada* cuja hora de fim ainda não passou. |
| **Estados de uma reserva** | *Confirmada*; *Cancelada pelo utilizador*; *Cancelada por prioridade docente*. |
| **Sala livre** | Sala sem nenhuma reserva *Confirmada* que se sobreponha ao intervalo pedido. |
| **Notificação interna** | Mensagem guardada no sistema e apresentada na área de notificações do utilizador (sem email nem SMS, conforme a visão). |

---

## 6.2 Regras de negócio

As regras estão separadas das funcionalidades (como definido no modelo de processo, ponto 4.2 c). Os valores abaixo são a **proposta do grupo** e serão validados com os Serviços Académicos (S1) na Sprint Review; mudar um valor não obriga a mudar a funcionalidade (ver RNF09).

| ID | Regra | Valor proposto |
|---|---|---|
| **RN01** | Horário de funcionamento em que é possível reservar | Segunda a sábado, das 08:00 às 23:00 |
| **RN02** | Granularidade e duração de uma reserva | Blocos de 30 minutos; duração mínima 30 min, máxima 4 h |
| **RN03** | Limite de reservas ativas por **aluno** | 3 |
| **RN04** | Antecedência máxima para reservar | Aluno: 14 dias; Docente: 60 dias |
| **RN05** | Prioridade entre perfis | Docente > Aluno. Um docente pode sobrepor-se a reservas de alunos; nunca a reservas de outro docente. Um aluno nunca se sobrepõe a ninguém. |
| **RN06** | Antecedência mínima para um docente se sobrepor a um aluno | A reserva do aluno tem de começar daqui a pelo menos 2 horas |
| **RN07** | Prazo para o próprio utilizador cancelar | Até à hora de início da reserva |
| **RN08** | Lotação de uma sala | Número inteiro entre 1 e 500 |
| **RN09** | Lista de equipamentos | Lista fixa: Projetor, Computadores, Quadro interativo, Bancada de laboratório, Sistema de som |

---

## 6.3 Requisitos funcionais

### RF01 — Autenticação com perfis fictícios
**Origem:** visão 1.3 (sem SSO/LDAP) · **Prioridade:** Must

O sistema deve permitir que um utilizador entre com uma conta pré-carregada (nome de utilizador e palavra-passe), associada a exatamente um perfil: Aluno, Docente ou Administrador.

**Critérios de aceitação**
- CA1: Com credenciais válidas, o utilizador entra e vê apenas as opções do seu perfil (ex.: um aluno não vê "Gerir salas").
- CA2: Com credenciais inválidas, é mostrada a mensagem "Credenciais inválidas" sem indicar qual dos campos está errado, e o utilizador continua sem sessão.
- CA3: Sem sessão iniciada, qualquer tentativa de aceder a uma página interna redireciona para o ecrã de entrada.
- CA4: Existem pelo menos 3 alunos, 2 docentes e 1 administrador pré-carregados para demonstração.

### RF02 — Registar sala
**Origem:** US01 · **Prioridade:** Must

O administrador deve poder registar uma sala com nome, lotação e equipamentos.

**Critérios de aceitação**
- CA1: Uma sala com nome novo, lotação válida (RN08) e zero ou mais equipamentos da lista RN09 é gravada e aparece no catálogo.
- CA2: Um nome igual a uma sala existente (ignorando maiúsculas/minúsculas e espaços no início e no fim) é recusado com a mensagem "Já existe uma sala com este nome".
- CA3: Lotação 0, negativa, decimal, superior a 500 ou não numérica é recusada e a sala não é gravada.
- CA4: Uma sala acabada de registar aparece logo na pesquisa seguinte de qualquer utilizador (RF05), sem reiniciar o sistema.

### RF03 — Editar sala
**Origem:** US01 · **Prioridade:** Must

O administrador deve poder alterar o nome, a lotação e os equipamentos de uma sala existente.

**Critérios de aceitação**
- CA1: As alterações gravadas são refletidas na pesquisa seguinte (ex.: retirar "Projetor" faz com que a sala deixe de aparecer numa pesquisa filtrada por "Projetor").
- CA2: As validações de RF02 (CA2 e CA3) aplicam-se também à edição.
- CA3: As reservas existentes da sala mantêm-se inalteradas após a edição.

### RF04 — Consultar catálogo de salas
**Origem:** US01 · **Prioridade:** Must

O administrador deve poder ver a lista de todas as salas registadas.

**Critérios de aceitação**
- CA1: A lista mostra, para cada sala, nome, lotação e equipamentos, ordenada alfabeticamente pelo nome.
- CA2: Cada linha dá acesso à edição da sala (RF03).

### RF05 — Pesquisar salas disponíveis
**Origem:** US02 · **Prioridade:** Must

Alunos e docentes devem poder pesquisar salas para um intervalo, com filtros opcionais de lotação mínima e equipamentos.

**Critérios de aceitação**
- CA1: Data, hora de início e hora de fim são obrigatórias; lotação mínima e equipamentos são opcionais.
- CA2: Só são apresentadas salas com lotação ≥ à lotação mínima indicada e que tenham **todos** os equipamentos selecionados.
- CA3: Cada sala apresentada mostra o seu estado no intervalo: *Livre*, *Ocupada por aluno* ou *Ocupada por docente*.
- CA4: Para um aluno, só as salas *Livres* têm a opção "Reservar". Para um docente, as salas *Livres* e *Ocupadas por aluno* têm a opção "Reservar".
- CA5: Um intervalo inválido (fim ≤ início, fora de RN01, fora dos blocos de RN02, no passado ou para além de RN04) é recusado com uma mensagem que indica a regra violada, e a pesquisa não é executada.
- CA6: Se nenhuma sala cumprir os filtros, é mostrada a mensagem "Nenhuma sala cumpre os filtros indicados".

### RF06 — Reservar sala (aluno)
**Origem:** US03 · **Prioridade:** Must

Um aluno deve poder reservar uma sala livre para um intervalo.

**Critérios de aceitação**
- CA1: Se a sala estiver livre no intervalo e todas as regras forem cumpridas, a reserva é criada no estado *Confirmada* e aparece em "As minhas reservas".
- CA2: Se existir qualquer reserva *Confirmada* (de aluno ou docente) que se sobreponha, a reserva é recusada com a mensagem "Sala ocupada neste horário".
- CA3: Se o aluno já tiver 3 reservas ativas (RN03), a 4.ª é recusada com a mensagem "Atingiu o limite de 3 reservas ativas".
- CA4: Reservas que violem RN01, RN02 ou RN04 são recusadas com a mensagem da regra violada.
- CA5: Duas reservas consecutivas da mesma sala (ex.: 10:00–11:00 e 11:00–12:00) são ambas aceites.

### RF07 — Reservar sala livre (docente)
**Origem:** US04 · **Prioridade:** Must

Um docente deve poder reservar uma sala livre para um intervalo.

**Critérios de aceitação**
- CA1: Se a sala estiver livre, a reserva é criada no estado *Confirmada*.
- CA2: Não existe limite de reservas ativas para docentes; aplica-se RN04 com o valor de 60 dias.
- CA3: Se existir uma reserva *Confirmada* de outro docente que se sobreponha, a reserva é recusada com a mensagem "Sala reservada por outro docente neste horário".

### RF08 — Sobrepor-se a reservas de alunos (prioridade docente)
**Origem:** US04 · **Prioridade:** Must

Um docente deve poder reservar uma sala ocupada apenas por alunos; as reservas dos alunos que se sobrepõem são canceladas.

**Critérios de aceitação**
- CA1: Antes de confirmar, o sistema mostra ao docente quantas reservas de alunos vão ser canceladas e pede confirmação explícita.
- CA2: Ao confirmar, a reserva do docente fica *Confirmada* e **todas** as reservas de alunos que se sobrepõem passam a *Cancelada por prioridade docente*, mesmo que a sobreposição seja parcial (ex.: docente 10:00–12:00, aluno 11:30–13:00 → a reserva do aluno é cancelada por inteiro).
- CA3: Se existir, no mesmo intervalo, pelo menos uma reserva de outro docente, a operação é recusada e **nenhuma** reserva de aluno é alterada.
- CA4: Se alguma das reservas de alunos afetadas começar daqui a menos de 2 horas (RN06), a operação é recusada com a mensagem "Não é possível sobrepor reservas de alunos que começam em menos de 2 horas" e nada é alterado.
- CA5: Cada cancelamento por prioridade fica registado com: reserva cancelada, aluno afetado, docente, reserva do docente e data/hora da operação.

### RF09 — Gerar notificação ao aluno afetado
**Origem:** US05 · **Prioridade:** Must

Quando uma reserva de aluno é cancelada por prioridade docente, o sistema deve gerar uma notificação interna para esse aluno.

**Critérios de aceitação**
- CA1: Por cada reserva cancelada em RF08 é criada exatamente uma notificação para o aluno titular, na mesma operação.
- CA2: A notificação indica a sala, a data, a hora de início e de fim da reserva cancelada e o motivo "Cancelada por prioridade docente".
- CA3: A notificação tem a opção "Procurar alternativa", que abre a pesquisa (RF05) já preenchida com a mesma data e o mesmo horário.
- CA4: Nenhuma notificação é enviada por email ou SMS (exclusão da visão 1.3).

### RF10 — Consultar notificações
**Origem:** US05 · **Prioridade:** Must

O aluno deve poder consultar as suas notificações.

**Critérios de aceitação**
- CA1: Em todas as páginas é visível um contador com o número de notificações não lidas.
- CA2: A lista de notificações está ordenada da mais recente para a mais antiga e mostra apenas notificações do utilizador com sessão iniciada.
- CA3: Abrir uma notificação marca-a como lida e o contador diminui uma unidade.

### RF11 — Consultar as minhas reservas
**Origem:** US06 · **Prioridade:** Should

Alunos e docentes devem poder ver as suas próprias reservas.

**Critérios de aceitação**
- CA1: A lista mostra apenas as reservas do utilizador com sessão iniciada, com sala, data, horário e estado.
- CA2: As reservas futuras aparecem primeiro, ordenadas por data e hora de início.
- CA3: As reservas *Canceladas por prioridade docente* continuam visíveis, com esse estado.

### RF12 — Cancelar a própria reserva
**Origem:** US06 · **Prioridade:** Should

Alunos e docentes devem poder cancelar uma reserva sua que ainda não começou.

**Critérios de aceitação**
- CA1: Só reservas *Confirmadas* cuja hora de início ainda não passou (RN07) têm a opção "Cancelar".
- CA2: Depois de cancelar, a reserva passa a *Cancelada pelo utilizador* e o intervalo aparece como *Livre* na pesquisa seguinte (se não houver outras reservas).
- CA3: Uma reserva cancelada deixa de contar para o limite RN03.
- CA4: Um utilizador não consegue cancelar reservas de outra pessoa (ver RNF04).

### RF13 — Consultar histórico e taxa de ocupação
**Origem:** US07 · **Prioridade:** Could

O administrador deve poder consultar o histórico de reservas e a taxa de ocupação por sala e período.

**Critérios de aceitação**
- CA1: Permite filtrar por sala (uma ou todas) e por período (data inicial e final).
- CA2: Lista as reservas do período com o estado de cada uma, incluindo os cancelamentos por prioridade registados em RF08 CA5.
- CA3: A taxa de ocupação de uma sala é calculada como (horas de reservas *Confirmadas* no período) ÷ (horas de funcionamento RN01 no período) × 100, apresentada com uma casa decimal. Ex.: 22 h reservadas numa semana de 90 h de funcionamento → 24,4 %.

---

## 6.4 Requisitos não funcionais

### RNF01 — Integridade em reservas simultâneas
**Categoria:** Fiabilidade · **Origem:** risco R-01

**Critérios de aceitação**
- CA1: Num teste automático em que 10 pedidos de reserva para a mesma sala e o mesmo intervalo são enviados em paralelo, exatamente 1 fica *Confirmado* e os outros 9 são recusados.
- CA2: Após correr toda a bateria de testes, uma consulta à base de dados não encontra nenhum par de reservas *Confirmadas* sobrepostas na mesma sala.

### RNF02 — Atomicidade da sobreposição docente
**Categoria:** Fiabilidade · **Origem:** US04, US05

**Critérios de aceitação**
- CA1: Num teste que simula uma falha a meio da operação de RF08, não fica gravada a reserva do docente, nenhum cancelamento de aluno e nenhuma notificação (tudo ou nada).

### RNF03 — Tempo de resposta
**Categoria:** Desempenho · **Origem:** risco R-07, stakeholder S6

**Critérios de aceitação**
- CA1: Com uma base de dados de teste com 100 salas e 10 000 reservas, 95 % de 100 pesquisas (RF05) respondem em 2 segundos ou menos, medidos no servidor de demonstração do grupo.
- CA2: Nas mesmas condições, 95 % de 100 criações de reserva (RF06/RF07) respondem em 2 segundos ou menos.

### RNF04 — Controlo de acesso
**Categoria:** Segurança · **Origem:** visão 1.2, risco R-05

**Critérios de aceitação**
- CA1: As permissões são verificadas no servidor em cada pedido, e não apenas escondendo botões na interface: um pedido direto de um aluno ou docente para criar ou editar salas é recusado.
- CA2: Um pedido de um utilizador para cancelar ou ver uma reserva de outro utilizador é recusado.
- CA3: Um pedido de um utilizador para ver as notificações de outro utilizador é recusado.
- CA4: Existe pelo menos um teste automático para cada um dos casos CA1 a CA3.

### RNF05 — Proteção das palavras-passe
**Categoria:** Segurança · **Origem:** stakeholder S5

**Critérios de aceitação**
- CA1: As palavras-passe são guardadas apenas como hash com um algoritmo próprio para palavras-passe (bcrypt ou Argon2); uma inspeção da tabela de utilizadores não mostra nenhuma palavra-passe em texto simples.

### RNF06 — Testes e manutenção
**Categoria:** Manutenibilidade · **Origem:** stakeholder S5, riscos R-04 e R-05, Definition of Done (modelo de processo 4.2 f)

**Critérios de aceitação**
- CA1: O módulo que aplica as regras RN01 a RN07 tem cobertura de linhas ≥ 80 %, medida pela ferramenta de cobertura e publicada na integração contínua.
- CA2: Existem testes para os casos de fronteira da sobreposição: reservas consecutivas, sobreposição parcial no início, no fim, reserva contida noutra e reserva que contém outra.
- CA3: Nenhum pull request é integrado na `main` com testes a falhar ou sem aprovação de outro elemento do grupo.

### RNF07 — Compatibilidade
**Categoria:** Portabilidade

**Critérios de aceitação**
- CA1: Os casos de uso UC01 a UC05 executam-se sem erros nas versões estáveis atuais do Chrome, Firefox e Edge, verificado por uma checklist manual em cada Sprint Review.
- CA2: Com uma janela de 360 px de largura, as páginas de pesquisa, reserva e notificações não têm deslocamento horizontal.

### RNF08 — Usabilidade (mensurável)
**Categoria:** Usabilidade · **Origem:** stakeholders S3 e S4

**Critérios de aceitação**
- CA1: Num teste com pelo menos 5 pessoas que nunca usaram o sistema, pelo menos 4 conseguem, sem ajuda, encontrar e reservar uma sala com projetor para um horário dado em 3 minutos ou menos.
- CA2: Todas as mensagens de recusa indicam a regra violada e o valor do limite (ex.: "Atingiu o limite de 3 reservas ativas"), nunca uma mensagem genérica como "Erro".

### RNF09 — Regras de negócio configuráveis
**Categoria:** Manutenibilidade · **Origem:** modelo de processo 4.2 c, stakeholder S2

**Critérios de aceitação**
- CA1: Os valores de RN01 a RN06 estão definidos num único ficheiro de configuração.
- CA2: Alterar um desses valores (ex.: RN03 de 3 para 2) e reiniciar o sistema muda o comportamento sem alterar código-fonte, verificado por um teste.

### RNF10 — Idioma e formatos
**Categoria:** Usabilidade

**Critérios de aceitação**
- CA1: Toda a interface está em português de Portugal.
- CA2: As datas são apresentadas no formato dd/mm/aaaa, as horas no formato de 24 horas, e todos os horários usam o fuso horário de Lisboa.
