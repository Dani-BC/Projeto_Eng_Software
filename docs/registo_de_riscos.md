# Registo de Riscos do Projeto (E2 — Requisitos e Plano Atualizado)
## Sistema Universitário de Gestão e Agendamento de Salas

---

## 1. Introdução e Metodologia

Este documento formaliza o processo contínuo de gestão de riscos do sistema de gestão e agendamento de salas universitárias, identificando eventos que podem afetar o cumprimento dos requisitos essenciais (*Must Have*), a qualidade técnica do código ou o prazo semestral do projeto. O registo é revisto em cada *Sprint Planning* e Retrospetiva, em coerência com a [Visão do Sistema](visao_do_sistema.md), o [Product Backlog](product_backlog.md) e o [Modelo de Processo](modelo_de_processo.md).

### 1.1. Escalas de Avaliação

#### Probabilidade
- **Baixa (1):** Improvável de ocorrer durante o ciclo de desenvolvimento e utilização prevista.
- **Média (2):** Evento plausível com probabilidade moderada de manifestação.
- **Alta (3):** Forte probabilidade de ocorrência sem a aplicação de medidas preventivas ativas.

#### Impacto
- **Baixo / Insignificante (1):** Desvios mínimos ou perturbações negligenciáveis, sem degradação das funções críticas de agendamento.
- **Moderado (2):** Degradação temporária de funcionalidades ou atrasos contornáveis no fluxo de trabalho.
- **Alto / Catastrófico (3):** Conflitos graves de horários (*double-booking*), falha nas regras de prioridade entre perfis, brechas de controlo de acesso ou incumprimento do núcleo essencial na entrega.

#### Matriz de Nível de Risco Global (Probabilidade × Impacto)

| Probabilidade \ Impacto | Baixo (1) | Moderado (2) | Alto (3) |
|:---|:---:|:---:|:---:|
| **Alta (3)** | Moderado (3) | Alto (6) | Alto / Crítico (9) |
| **Média (2)** | Baixo (2) | Moderado (4) | Alto (6) |
| **Baixa (1)** | Baixo (1) | Baixo (2) | Moderado (3) |

- **Baixo (1–2):** Risco aceitável com monitorização periódica regular.
- **Moderado (3–4):** Exige medidas preventivas ativas e plano de contingência preparado.
- **Alto (6–9):** Prioridade crítica de gestão; requer intervenção imediata nas tarefas do Sprint.

---

### 1.2. Tipologia de Estratégias de Gestão de Risco
- **Evitar:** Eliminar a causa-raiz ou ajustar a arquitetura e as regras de negócio para impedir a ocorrência do risco.
- **Mitigar:** Implementar ações preventivas para diminuir a probabilidade de ocorrência ou atenuar o impacto caso ocorra.
- **Transferir:** Alocar a responsabilidade operacional ou técnica a terceiros (não aplicável aos riscos internos de desenvolvimento desta equipa).
- **Aceitar:** Reconhecer a possibilidade do risco e definir um plano de contingência acionável caso se justifique.

---

### 1.3. Abordagem aos Riscos de Inteligência Artificial
O sistema final **não** integra funcionalidades ou assistentes de IA no produto. A utilização de Inteligência Artificial restringe-se exclusivamente ao **processo de desenvolvimento** (geração assistida de código, rascunhos de testes e apoio à documentação), sendo controlada pelas regras da *Definition of Done* definidas no [Modelo de Processo](modelo_de_processo.md): revisão humana obrigatória por outro elemento da equipa, aplicação de TDD para regras críticas de domínio e validação automatizada antes de aceitar alterações na branch principal.

---

## 2. Matriz Resumo dos Riscos Identificados

| ID | Título do Risco | Categoria | Probabilidade | Impacto | Nível Global | Estratégia | Responsável |
|:---|:---|:---|:---:|:---:|:---:|:---:|:---|
| **R-01** | Concorrência e sobreposição em reservas simultâneas (*US03*, *US04*) | Técnico / Concorrência | Alta | Alto | **Alto** | Evitar | Matheus Alves |
| **R-02** | Falha na regra de prioridade (Docente > Aluno) e na notificação interna (*US04*, *US05*) | Regras de Negócio | Média | Alto | **Alto** | Mitigar | Daniel BC |
| **R-03** | Código gerado por IA com erros em conflitos de horário e casos de fronteira | Risco de IA (Desenvolvimento) | Alta | Alto | **Alto** | Mitigar | Gabriel Reis |
| **R-04** | Testes gerados por IA escritos à medida do código em vez dos critérios de aceitação | Risco de IA (Desenvolvimento) | Média | Alto | **Alto** | Evitar | Miguel Laria |
| **R-05** | Vulnerabilidades de controlo de acesso e dependências inventadas em código gerado por IA | Risco de IA (Desenvolvimento) | Média | Alto | **Alto** | Mitigar | Matheus Alves |
| **R-06** | Edição de salas pelo Administrador invalidar reservas futuras ativas (*US01*) | Integridade de Dados | Média | Moderado | **Moderado** | Mitigar | Daniel BC |
| **R-07** | Alterações tardias ou ambiguidade nas regras de prioridade e cancelamento (*US04*, *US06*) | Requisitos / Processo | Média | Moderado | **Moderado** | Mitigar | Miguel Laria |
| **R-08** | Atraso no desenvolvimento e risco de não fechar o núcleo *Must Have* (*US01*–*US05*) | Gestão / Prazo | Média | Alto | **Alto** | Mitigar | Gabriel Reis |

---

## 3. Fichas Detalhadas de Risco

### [R-01] Concorrência e Sobreposição em Reservas Simultâneas (*US03*, *US04*)
- **Categoria:** Técnico / Concorrência e Transações
- **Descrição:** Dois utilizadores tentarem reservar a mesma sala para intervalos horários coincidentes ao mesmo tempo, provocando dupla reserva (*double-booking*) caso a verificação de disponibilidade e a gravação na base de dados não sejam atómicas.
- **Probabilidade:** Alta
- **Impacto:** Alto (Inviabiliza o objetivo principal do sistema e gera conflitos de ocupação no espaço físico)
- **Nível de Risco:** **Alto**
- **Estratégia:** **Evitar**
- **Plano de Mitigação:**
  - **Ações Preventivas:** Executar a verificação de conflitos de horário e a criação da reserva dentro de uma transação atómica na base de dados (com nível de isolamento adequado ou bloqueio do registo da sala durante a operação).
  - **Plano de Contingência:** Caso ocorra rejeição por conflito concorrente, devolver mensagem clara ao segundo utilizador e redirecioná-lo para a pesquisa de salas livres no mesmo horário (*US02*).
- **Responsável:** Matheus Alves

---

### [R-02] Falha na Regra de Prioridade (Docente > Aluno) e na Notificação Interna (*US04*, *US05*)
- **Categoria:** Regras de Negócio / Domínio
- **Descrição:** Ao um Professor reservar uma sala já ocupada por um Aluno (*US04*), o sistema permitir incorretamente a sobreposição sobre outro Professor, não cancelar corretamente a reserva do Aluno afetado, ou falhar a emissão do alerta na área de notificações internas da aplicação (*US05*).
- **Probabilidade:** Média
- **Impacto:** Alto (Compromete a principal regra de negócio do sistema e deixa o estudante sem aviso atempado)
- **Nível de Risco:** **Alto**
- **Estratégia:** **Mitigar**
- **Plano de Mitigação:**
  - **Ações Preventivas:** Separar explicitamente a validação de permissões por perfil (Aluno, Professor, Administrador) no backend; garantir que a sobreposição docente e a criação da notificação interna para o aluno afetado ocorrem na mesma transação lógica.
  - **Plano de Contingência:** Registar em log todas as sobreposições de reserva e disponibilizar consulta direta do estado das reservas próprias (*US06*) para que o aluno confirme se a marcação continua ativa.
- **Responsável:** Daniel BC

---

### [R-03] Código Gerado por IA com Erros em Conflitos de Horário e Casos de Fronteira
- **Categoria:** Risco de IA (Processo de Desenvolvimento)
- **Descrição:** Ferramentas de IA gerarem lógica aparentemente funcional para deteção de sobreposição de horários, mas com falhas subtis em casos de fronteira — por exemplo, bloquear reservas contíguas válidas (`10:00–11:00` e `11:00–12:00` por uso incorreto de `<=` em vez de `<`), ignorar reservas que englobam totalmente outra, ou falhar na ordenação de datas/horas.
- **Probabilidade:** Alta
- **Impacto:** Alto (Produz falsos conflitos ou permite sobreposições reais no núcleo do sistema)
- **Nível de Risco:** **Alto**
- **Estratégia:** **Mitigar**
- **Plano de Mitigação:**
  - **Ações Preventivas:** Aplicar TDD na lógica de conflitos e prioridades: escrever primeiro os testes unitários para todos os cenários de fronteira (intervalo igual, contíguo, parcial à esquerda/direita, contido e envolvente) antes de aceitar código assistido por IA; revisão linha a linha em *Pull Request*.
  - **Plano de Contingência:** Sempre que um defeito de horário for detetado em testes ou *Sprint Review*, adicionar um novo caso de teste de regressão antes de corrigir a função de validação.
- **Responsável:** Gabriel Reis

---

### [R-04] Testes Gerados por IA Escritos à Medida do Código em vez dos Critérios de Aceitação
- **Categoria:** Risco de IA (Processo de Desenvolvimento)
- **Descrição:** A equipa utilizar IA para gerar os testes automáticos a partir do código já implementado, resultando em testes que apenas confirmam o comportamento atual (eventualmente errado) em vez de verificarem os critérios de aceitação das *User Stories* (`US01`–`US07`), criando falsa confiança na cobertura de testes.
- **Probabilidade:** Média
- **Impacto:** Alto (Defeitos críticos nas regras de reserva e prioridade passam despercebidos até à entrega ou defesa)
- **Nível de Risco:** **Alto**
- **Estratégia:** **Evitar**
- **Plano de Mitigação:**
  - **Ações Preventivas:** Redigir os casos de teste a partir dos critérios de aceitação do [Product Backlog](product_backlog.md) e **não** a partir da implementação; exigir que a revisão do *Pull Request* seja feita por um membro diferente de quem gerou o código/testes, validando explicitamente as asserções dos testes.
  - **Plano de Contingência:** Realizar sessões de testes exploratórios manuais em equipa antes de cada *Sprint Review* para cruzar o comportamento real da interface com o backlog.
- **Responsável:** Miguel Laria

---

### [R-05] Vulnerabilidades de Controlo de Acesso e Dependências Inventadas em Código Gerado por IA
- **Categoria:** Risco de IA (Processo de Desenvolvimento)
- **Descrição:** Código gerado por assistentes de IA omitir validações de perfil no servidor (permitindo, por exemplo, que um Aluno invoque ações exclusivas de Professor na `US04` ou de Administrador na `US01`), introduzir consultas inseguras à base de dados ou sugerir bibliotecas/pacotes inexistentes ou incompatíveis (*hallucinated packages*).
- **Probabilidade:** Média
- **Impacto:** Alto (Quebra de integridade entre perfis ou falhas de compilação/segurança na entrega)
- **Nível de Risco:** **Alto**
- **Estratégia:** **Mitigar**
- **Plano de Mitigação:**
  - **Ações Preventivas:** Proibir a adição de dependências sugeridas por IA sem verificação prévia no repositório oficial da linguagem/framework; validar obrigatoriamente o papel do utilizador autenticado em todos os *endpoints* críticos e executar testes negativos de autorização (ex.: Aluno a tentar criar sala ou sobrepor reserva).
  - **Plano de Contingência:** Reverter o *commit* ou *Pull Request* problemático e reimplementar manualmente a validação de permissões afetada antes do fecho do Sprint.
- **Responsável:** Matheus Alves

---

### [R-06] Edição de Salas pelo Administrador Invalidar Reservas Futuras Ativas (*US01*)
- **Categoria:** Integridade de Dados / Regras de Negócio
- **Descrição:** Um Administrador editar o catálogo de salas (*US01*) — reduzindo a lotação máxima, removendo um equipamento (ex.: projetor) ou desativando uma sala — enquanto existem reservas futuras ativas efetuadas por Alunos ou Professores que dependiam das características anteriores.
- **Probabilidade:** Média
- **Impacto:** Moderado (Inconsistência entre a reserva confirmada e as condições reais da sala)
- **Nível de Risco:** **Moderado**
- **Estratégia:** **Mitigar**
- **Plano de Mitigação:**
  - **Ações Preventivas:** Antes de confirmar alterações destrutivas ou redução de lotação/equipamentos numa sala, o sistema verifica se existem reservas futuras ativas e apresenta aviso ao Administrador, exigindo confirmação explícita ou bloqueando a remoção direta enquanto houver marcações futuras.
  - **Plano de Contingência:** Caso a alteração seja confirmada, gerar notificação interna na plataforma aos utilizadores com reservas futuras nessa sala para que possam reagendar (*US02*, *US03*, *US04*).
- **Responsável:** Daniel BC

---

### [R-07] Alterações Tardias ou Ambiguidade nas Regras de Prioridade e Cancelamento (*US04*, *US06*)
- **Categoria:** Requisitos / Gestão do Processo
- **Descrição:** Indefinições sobre detalhes das regras de negócio — como limite máximo de reservas ativas por aluno (*US03*), antecedência mínima para cancelamento (*US06*) ou critérios exatos de sobreposição (*US04*) — provocarem retrabalho significativo caso mudem a meio de um Sprint.
- **Probabilidade:** Média
- **Impacto:** Moderado (Desperdício de tempo de desenvolvimento e degradação da arquitetura por alterações sucessivas)
- **Nível de Risco:** **Moderado**
- **Estratégia:** **Mitigar**
- **Plano de Mitigação:**
  - **Ações Preventivas:** Isolar as regras de negócio (limites, prazos e precedência entre perfis) em módulos/serviços dedicados, separados da camada de interface; qualquer alteração de regra só entra no Sprint seguinte após atualização do critério de aceitação no backlog (conforme [Modelo de Processo](modelo_de_processo.md) §4.5).
  - **Plano de Contingência:** Realizar *refactoring* focado no módulo de regras no início do Sprint seguinte e atualizar os testes automatizados correspondentes.
- **Responsável:** Miguel Laria

---

### [R-08] Atraso no Desenvolvimento e Risco de Não Fechar o Núcleo *Must Have* (*US01*–*US05*)
- **Categoria:** Gestão de Projeto / Prazo e Âmbito
- **Descrição:** Subestimação do esforço necessário para implementar ponta a ponta a lógica de conflitos, prioridades e testes num semestre curto, colocando em risco a conclusão estável das 5 histórias essenciais (*Must Have*) até às entregas E3 e E4.
- **Probabilidade:** Média
- **Impacto:** Alto (Entrega de um sistema incompleto ou sem validação ponta a ponta dos fluxos principais)
- **Nível de Risco:** **Alto**
- **Estratégia:** **Mitigar**
- **Plano de Mitigação:**
  - **Ações Preventivas:** Seguir estritamente a priorização MoSCoW do [Product Backlog](product_backlog.md), implementando primeiro `US01` a `US05` de forma vertical (interface + lógica + persistência + testes) antes de iniciar itens *Should Have* (`US06`) ou *Could Have* (`US07`).
  - **Plano de Contingência:** Caso ocorra atraso em algum Sprint, congelar o desenvolvimento de `US06` e `US07` e concentrar toda a equipa na estabilização e cobertura de testes do núcleo `US01`–`US05`.
- **Responsável:** Gabriel Reis
