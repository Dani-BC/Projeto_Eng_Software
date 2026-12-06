# 9. Requisitos Rejeitados e Reescritos

**Projeto:** Reserva de salas da Faculdade
**Entrega:** E2 — Requisitos e modelação (ficheiro: `docs/requisitos_rejeitados.md`)

## 9.1 Como usámos a IA

Pedimos a um assistente de IA uma primeira lista de requisitos a partir da visão e do backlog da E1. Cada requisito proposto foi revisto pelo grupo com quatro perguntas:

1. **Está dentro do âmbito?** Respeita as exclusões da visão (ponto 1.3)?
2. **É verificável?** Conseguimos escrever um teste que passa ou falha sem discussão?
3. **É claro?** Duas pessoas diferentes implementariam a mesma coisa?
4. **Está certo?** Está de acordo com as regras do domínio e com o que os stakeholders pediram?

Se a resposta a alguma pergunta foi "não", o requisito foi **rejeitado** ou **reescrito**. Também revimos os critérios de aceitação do backlog da E1 e de outros documentos, que tinham partes geradas com IA, e incluímos aqui os que corrigimos.

---

## 9.2 Lista de requisitos rejeitados ou reescritos

| # | Requisito proposto pela IA | Decisão | Razão | Versão final |
|---|---|---|---|---|
| **REJ01** | "O sistema deve ser rápido e ter uma interface intuitiva e fácil de usar." | Reescrito | **Ambíguo e não verificável.** "Rápido", "intuitivo" e "fácil" não têm um valor que se possa medir; nenhum teste consegue dizer se passou ou falhou. | RNF03 (95 % das pesquisas em ≤ 2 s com 100 salas e 10 000 reservas) e RNF08 (4 em 5 utilizadores reservam uma sala em ≤ 3 min sem ajuda). |
| **REJ02** | "Quando um docente se sobrepõe a uma reserva, o sistema deve enviar ao aluno um email e uma notificação push." | Reescrito | **Fora do âmbito.** A visão (1.3) exclui explicitamente email, SMS e outros canais externos. O mesmo erro aparecia no registo de riscos da E1 (R-02). | RF09 e RF10: notificação interna, visível na área de notificações da aplicação. |
| **REJ03** | "O sistema deve realocar automaticamente a reserva do aluno afetado para outra sala com capacidade idêntica." | Rejeitado | **Errado para o domínio.** O sistema não sabe de que equipamentos ou localização o aluno precisa, por isso pode escolher uma sala que não lhe serve, sem o aluno pedir. Também não está garantido que exista uma sala livre. | Substituído pela opção "Procurar alternativa" (RF09 CA3): o aluno escolhe a nova sala com a pesquisa já preenchida. |
| **REJ04** | Critério de aceitação da US04 (E1): "Cancela/desloca automaticamente a reserva do aluno afetado." | Reescrito | **Ambíguo.** "Cancela/desloca" descreve dois comportamentos diferentes, e não diz o que acontece com sobreposições parciais nem com vários alunos afetados. | RF08 CA2: todas as reservas de alunos sobrepostas (incluindo parcialmente) são canceladas por inteiro e ficam no estado *Cancelada por prioridade docente*. |
| **REJ05** | Critério de aceitação da US03 (E1): "Aplica regras de negócio (ex.: limite máximo de reservas ativas por aluno)." | Reescrito | **Não verificável.** "Ex.: limite máximo" não diz qual é o limite nem que outras regras existem. Não se consegue escrever o teste. | RN01 a RN04 com valores concretos (ex.: máximo de 3 reservas ativas) e RF06 CA3 e CA4. |
| **REJ06** | "O sistema deve sincronizar as reservas com o horário letivo oficial da instituição." | Rejeitado | **Fora do âmbito.** A visão (1.3) exclui a integração com sistemas externos de horários. Este requisito vinha da ideia de "ERP académico" que o professor apontou no feedback da E1 como estando fora do âmbito. | — |
| **REJ07** | "O sistema deve incluir um assistente de IA que permita reservar salas em linguagem natural." | Rejeitado | **Fora do âmbito.** Não faz parte da visão nem do backlog, e acrescentaria um risco grande (respostas erradas do modelo) sem resolver nenhum problema descrito pelos stakeholders. | — |
| **REJ08** | "Os utilizadores devem fazer check-in na sala com um código QR; se não o fizerem nos primeiros 15 minutos, a reserva é libertada." | Rejeitado | **Fora do âmbito.** A visão (1.3) exclui o controlo físico de acessos e o sistema só gere a reserva lógica. Útil para o problema das "reservas que nunca são usadas" (S1), mas fica para uma versão futura. | — |
| **REJ09** | "Quando uma reserva é cancelada, a sala deve ser atribuída automaticamente ao primeiro utilizador da lista de espera." | Rejeitado | **Fora do âmbito.** Não existe lista de espera na visão nem no backlog. Acrescentaria um caso de uso novo e regras novas (ordem, prazo de aceitação) que ninguém pediu. | RF12 CA2: ao cancelar, a sala volta a aparecer como *Livre* na pesquisa. |
| **REJ10** | "A prioridade deve seguir a ordem: exames > aulas > reuniões > eventos > estudo." | Rejeitado (por agora) | **Fora do âmbito desta versão.** A visão define a prioridade por **perfil** (docente > aluno) e não por **tipo de atividade**. Classificar atividades exigiria novos campos e regras que não estão no backlog. Fica registado como pedido a validar com S1 e S2. | RN05: prioridade por perfil. |
| **REJ11** | "O sistema deve ser seguro e proteger os dados dos utilizadores." | Reescrito | **Não verificável.** "Seguro" não diz contra o quê nem como se comprova. | RNF04 (permissões verificadas no servidor, com testes para cada caso) e RNF05 (palavras-passe com hash). |
| **REJ12** | "O sistema deve suportar 10 000 utilizadores em simultâneo com 99,99 % de disponibilidade." | Rejeitado | **Não verificável no nosso contexto e desproporcionado.** O grupo não tem meios para medir 99,99 % de disponibilidade (cerca de 52 minutos de falha por ano) num projeto de um semestre, e o número de utilizadores não vem de nenhum dado. | RNF03, com uma carga que conseguimos reproduzir e medir. |

---

## 9.3 Resumo

| Razão | Requisitos |
|---|---|
| Ambíguo | REJ01, REJ04 |
| Não verificável | REJ01, REJ05, REJ11, REJ12 |
| Fora do âmbito | REJ02, REJ06, REJ07, REJ08, REJ09, REJ10 |
| Errado | REJ03 |

| Decisão | Total |
|---|:---:|
| Rejeitados | 7 |
| Reescritos | 5 |
| **Total** | **12** |

O padrão mais frequente foi a IA propor funcionalidades **fora do âmbito**, normalmente "boas ideias" de sistemas maiores (integrações, IA, IoT, listas de espera). O segundo foi usar **adjetivos sem valor medido** ("rápido", "seguro", "intuitivo"). Em ambos os casos a correção foi a mesma: voltar à visão e ao backlog e exigir um número ou um comportamento observável.
