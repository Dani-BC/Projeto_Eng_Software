# 7. Casos de Uso

**Projeto:** Reserva de salas da Faculdade
**Entrega:** E2 — Requisitos e modelação (ficheiro: `docs/casos_de_uso.md`)

---

## 7.1 Atores

| Ator | Descrição |
|---|---|
| **Aluno** | Pesquisa e reserva salas para estudo ou trabalho de grupo. Pode perder reservas por prioridade docente. |
| **Docente** | Pesquisa e reserva salas para atividades letivas. Tem prioridade sobre os alunos (RN05). |
| **Administrador** | Serviços Académicos / Gestão de Espaços. Gere o catálogo de salas e consulta a ocupação. |

Não existem atores externos (sistemas de horários, email, SSO), porque estão excluídos do âmbito na visão (ponto 1.3).

---

## 7.2 Diagrama de casos de uso

```mermaid
flowchart LR
    aluno(["👤 Aluno"])
    docente(["👤 Docente"])
    admin(["👤 Administrador"])

    subgraph sistema["Sistema de Reserva de Salas"]
        direction TB
        UC00(["UC00 Autenticar-se"])
        UC01(["UC01 Gerir salas"])
        UC02(["UC02 Pesquisar salas disponíveis"])
        UC03(["UC03 Reservar sala (aluno)"])
        UC04(["UC04 Reservar sala com prioridade (docente)"])
        UC05(["UC05 Consultar notificações"])
        UC06(["UC06 Consultar e cancelar as minhas reservas"])
        UC07(["UC07 Consultar histórico e ocupação"])
    end

    aluno --- UC02
    aluno --- UC03
    aluno --- UC05
    aluno --- UC06

    docente --- UC02
    docente --- UC04
    docente --- UC06

    admin --- UC01
    admin --- UC07

    UC03 -. "«include»" .-> UC02
    UC04 -. "«include»" .-> UC02
```

**Notas sobre o diagrama**
- Todos os casos de uso exigem sessão iniciada, ou seja, incluem **UC00 Autenticar-se**. Para não sobrecarregar o diagrama, essas setas «include» não estão desenhadas.
- UC03 e UC04 incluem UC02 porque a reserva é sempre feita a partir do resultado de uma pesquisa.
- O cancelamento das reservas de alunos e a geração de notificações não são casos de uso próprios: são efeitos de UC04 executados pelo sistema, sem um ator a pedi-los (RF08, RF09). O aluno vê o resultado em UC05.
- Os casos de uso a implementar de ponta a ponta são **UC01 a UC05** (histórias *Must Have* US01 a US05). UC06 (*Should*) e UC07 (*Could*) aparecem no diagrama para mostrar o âmbito completo, mas só entram se houver capacidade (ver modelo de processo 4.3).

---

## 7.3 Descrição dos casos de uso a implementar

### UC01 — Gerir salas

| Campo | Descrição |
|---|---|
| **Ator principal** | Administrador |
| **Objetivo** | Manter o catálogo de salas (nome, lotação, equipamentos) atualizado. |
| **História de origem** | US01 |
| **Pré-condições** | O administrador tem sessão iniciada (UC00). |
| **Pós-condições (sucesso)** | A sala fica gravada e disponível de imediato na pesquisa (UC02). |
| **Requisitos** | RF02, RF03, RF04, RNF04 |

**Fluxo principal (registar sala)**
1. O administrador abre "Gerir salas".
2. O sistema mostra o catálogo de salas ordenado por nome (RF04).
3. O administrador escolhe "Nova sala".
4. O sistema mostra o formulário com nome, lotação e a lista de equipamentos (RN09).
5. O administrador preenche os campos e confirma.
6. O sistema valida os dados (RF02 CA2, CA3), grava a sala e volta ao catálogo com a nova sala visível.

**Fluxos alternativos**
- **3a. Editar sala existente:** o administrador escolhe uma sala do catálogo; o sistema mostra o formulário preenchido; continua no passo 5 e o sistema aplica RF03.
- **6a. Nome duplicado:** o sistema mostra "Já existe uma sala com este nome", mantém os dados no formulário e volta ao passo 5.
- **6b. Lotação inválida:** o sistema indica o intervalo válido (1 a 500), mantém os dados no formulário e volta ao passo 5.

---

### UC02 — Pesquisar salas disponíveis

| Campo | Descrição |
|---|---|
| **Ator principal** | Aluno ou Docente |
| **Objetivo** | Encontrar salas adequadas para um intervalo, com lotação e equipamentos pretendidos. |
| **História de origem** | US02 |
| **Pré-condições** | O utilizador tem sessão iniciada (UC00). |
| **Pós-condições (sucesso)** | O utilizador vê a lista de salas que cumprem os filtros e o estado de cada uma no intervalo. Nada é alterado no sistema. |
| **Requisitos** | RF05, RNF03, RNF08 |

**Fluxo principal**
1. O utilizador abre "Pesquisar salas".
2. O sistema mostra o formulário de pesquisa: data, hora de início, hora de fim (obrigatórios), lotação mínima e equipamentos (opcionais).
3. O utilizador preenche os campos e pede a pesquisa.
4. O sistema valida o intervalo (RN01, RN02, RN04).
5. O sistema apresenta as salas com lotação ≥ à pedida e com todos os equipamentos escolhidos, cada uma com o estado *Livre*, *Ocupada por aluno* ou *Ocupada por docente*.
6. O sistema mostra a opção "Reservar" nas salas que o perfil do utilizador pode reservar (RF05 CA4).

**Fluxos alternativos**
- **4a. Intervalo inválido:** o sistema mostra a mensagem com a regra violada e volta ao passo 3 sem executar a pesquisa.
- **5a. Nenhum resultado:** o sistema mostra "Nenhuma sala cumpre os filtros indicados" e mantém os filtros para o utilizador os alterar.
- **1a. Vindo de uma notificação:** o utilizador chega a partir de "Procurar alternativa" (UC05); o formulário já está preenchido com a data e o horário da reserva cancelada; continua no passo 3.

---

### UC03 — Reservar sala (aluno)

| Campo | Descrição |
|---|---|
| **Ator principal** | Aluno |
| **Objetivo** | Garantir uma sala livre para estudo ou trabalho de grupo. |
| **História de origem** | US03 |
| **Pré-condições** | O aluno tem sessão iniciada e fez uma pesquisa (UC02) em que a sala aparece como *Livre*. |
| **Pós-condições (sucesso)** | Existe uma reserva *Confirmada* do aluno para a sala e o intervalo; a sala passa a *Ocupada por aluno* nesse intervalo. |
| **Requisitos** | RF06, RNF01, RNF04, RNF08, RNF09 |
| **Regras** | RN01, RN02, RN03, RN04 |

**Fluxo principal**
1. *(inclui UC02)* O aluno pesquisa e escolhe "Reservar" numa sala *Livre*.
2. O sistema mostra um resumo (sala, data, horário) e pede confirmação.
3. O aluno confirma.
4. O sistema verifica, numa única operação, que a sala continua livre e que as regras RN01 a RN04 são cumpridas.
5. O sistema grava a reserva como *Confirmada* e mostra a mensagem de sucesso.

**Fluxos alternativos**
- **4a. Sala ocupada entretanto** (outro utilizador reservou entre os passos 1 e 4): o sistema mostra "Sala ocupada neste horário" e volta aos resultados da pesquisa atualizados (RNF01).
- **4b. Limite de reservas ativas atingido:** o sistema mostra "Atingiu o limite de 3 reservas ativas" e não grava nada.
- **3a. O aluno desiste:** o sistema volta aos resultados da pesquisa sem gravar nada.

---

### UC04 — Reservar sala com prioridade (docente)

| Campo | Descrição |
|---|---|
| **Ator principal** | Docente |
| **Atores afetados** | Aluno(s) cuja reserva é cancelada (não interagem neste caso de uso) |
| **Objetivo** | Garantir uma sala para uma atividade docente, mesmo que esteja reservada por alunos. |
| **Histórias de origem** | US04, US05 |
| **Pré-condições** | O docente tem sessão iniciada e fez uma pesquisa (UC02) em que a sala aparece como *Livre* ou *Ocupada por aluno*. |
| **Pós-condições (sucesso)** | Existe uma reserva *Confirmada* do docente. Todas as reservas de alunos que se sobrepunham estão *Canceladas por prioridade docente*, o cancelamento está registado e cada aluno afetado tem uma notificação. |
| **Requisitos** | RF07, RF08, RF09, RNF01, RNF02, RNF04, RNF09 |
| **Regras** | RN01, RN02, RN04, RN05, RN06 |

**Fluxo principal (sala ocupada por aluno)**
1. *(inclui UC02)* O docente pesquisa e escolhe "Reservar" numa sala *Ocupada por aluno*.
2. O sistema mostra um resumo com a sala, o horário e o aviso "Esta reserva vai cancelar N reserva(s) de alunos".
3. O docente confirma.
4. O sistema verifica, numa única operação, que não há reservas de docentes sobrepostas e que nenhuma reserva de aluno afetada começa em menos de 2 horas (RN06).
5. O sistema grava a reserva do docente como *Confirmada*.
6. O sistema muda todas as reservas de alunos sobrepostas para *Cancelada por prioridade docente* e regista cada cancelamento (RF08 CA5).
7. O sistema cria uma notificação para cada aluno afetado (RF09).
8. O sistema mostra ao docente a mensagem de sucesso. Os passos 5 a 7 são gravados juntos ou não são gravados de todo (RNF02).

**Fluxos alternativos**
- **1a. Sala livre:** o docente escolhe "Reservar" numa sala *Livre*; o sistema mostra o resumo sem aviso; após confirmação, grava a reserva (RF07) e o caso de uso termina sem os passos 6 e 7.
- **4a. Outro docente reservou a sala entretanto:** o sistema mostra "Sala reservada por outro docente neste horário" e nada é alterado.
- **4b. Reserva de aluno começa em menos de 2 horas:** o sistema mostra a mensagem de RF08 CA4 e nada é alterado.
- **3a. O docente desiste:** o sistema volta aos resultados da pesquisa sem alterar nada.

---

### UC05 — Consultar notificações

| Campo | Descrição |
|---|---|
| **Ator principal** | Aluno |
| **Objetivo** | Saber que uma reserva foi cancelada por prioridade docente e procurar uma alternativa. |
| **História de origem** | US05 |
| **Pré-condições** | O aluno tem sessão iniciada. |
| **Pós-condições (sucesso)** | As notificações abertas ficam marcadas como lidas. |
| **Requisitos** | RF09, RF10, RNF04 |

**Fluxo principal**
1. O sistema mostra, em todas as páginas, o contador de notificações não lidas (RF10 CA1).
2. O aluno abre a área de notificações.
3. O sistema lista as notificações do aluno, da mais recente para a mais antiga.
4. O aluno abre uma notificação.
5. O sistema mostra sala, data, horário e motivo do cancelamento, marca a notificação como lida e atualiza o contador.

**Fluxos alternativos**
- **3a. Sem notificações:** o sistema mostra "Não tem notificações".
- **5a. Procurar alternativa:** o aluno escolhe "Procurar alternativa"; o sistema abre UC02 com a data e o horário já preenchidos (UC02, fluxo 1a).

---

## 7.4 Casos de uso fora da implementação inicial (resumo)

| ID | Caso de uso | Ator | História | Prioridade | Requisitos |
|---|---|---|---|---|---|
| UC00 | Autenticar-se | Todos | — (visão 1.3) | Must (suporte) | RF01, RNF05 |
| UC06 | Consultar e cancelar as minhas reservas | Aluno, Docente | US06 | Should | RF11, RF12 |
| UC07 | Consultar histórico e ocupação | Administrador | US07 | Could | RF13 |

UC00 é implementado com os restantes porque é pré-condição de todos, mas é um mecanismo simples (contas fictícias pré-carregadas) e por isso não é contado como um dos casos de uso principais.
