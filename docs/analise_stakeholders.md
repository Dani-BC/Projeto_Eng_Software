# 2 Análise de Stakeholders
 
Sistema web de reserva de salas da faculdade. Os stakeholders são fictícios, mas plausíveis.
 
## 2.1 Identificação dos stakeholders
 
| ID | Stakeholder | Tipo |
|----|-------------|------|
| S1 | Serviços Académicos (gestão de salas) | Equipa interna |
| S2 | Direção da Faculdade | Cliente |
| S3 | Docentes | Utilizadores |
| S4 | Estudantes | Utilizadores / comunidade |
| S5 | Serviços Informáticos | Equipa de manutenção |
| S6 | Fornecedor de alojamento | Fornecedor |
 
## 2.2 Interesse, influência e conflitos
 
| ID | Stakeholder | Interesse | Influência | Conflitos |
|----|-------------|-----------|------------|-----------|
| S1 | Serviços Académicos | **Alto.** Ver todas as reservas num só sítio e resolver menos conflitos à mão. | **Alta.** Gerem as salas e validam as regras de reserva. | Com S3 e S4, quando precisam de uma sala já reservada (por exemplo, para uma aula de reposição ou um exame). |
| S2 | Direção da Faculdade | **Baixo.** Interessa-lhe o melhor uso das salas, não o dia a dia do sistema. | **Alta.** Aprova o projeto e define as regras de prioridade. | Com S4, se as regras de prioridade forem vistas como injustas para os estudantes. |
| S3 | Docentes | **Alto.** Reservar salas rapidamente e ter prioridade sobre os estudantes. | **Baixa.** Usam o sistema, mas não decidem sobre ele. | Com S4, quando ambos querem a mesma sala no mesmo horário. Com S1, se perderem a reserva sem aviso. |
| S4 | Estudantes | **Alto.** Ver salas livres, reservá-las para estudo e cancelar facilmente. | **Baixa.** São o grupo maior, mas sem poder de decisão. | Com S3, porque a prioridade dos docentes pode anular as suas reservas. Com S1 e S2, se sentirem que são sempre preteridos. |
| S5 | Serviços Informáticos | **Baixo.** Querem um sistema simples, seguro e fácil de manter. | **Alta.** Podem recusar instalar ou manter o sistema. | Com a equipa de desenvolvimento, pelo receio de código gerado por IA difícil de manter. Com S2, por ser mais um sistema a seu cargo. |
| S6 | Fornecedor de alojamento | **Baixo.** Uso de recursos dentro do contratado. | **Baixa.** Só fornece a infraestrutura. | Com S5, em picos de utilização (por exemplo, no início do semestre) que ultrapassem o contratado. |
 
### Matriz influência / interesse
 
| | Interesse baixo | Interesse alto |
|---|---|---|
| **Influência alta** | S2, S5: manter satisfeito | S1: gerir de perto |
| **Influência baixa** | S6: monitorizar | S3, S4: manter informado |
 
## 2.3 Expectativas e posição face ao sistema
 
| ID | Necessidades | Preocupações | Impacto do sistema | Apoio ou resistência |
|----|--------------|--------------|--------------------|----------------------|
| S1 | Ver todas as reservas e resolver conflitos. | Reservas que nunca são usadas. | Positivo: menos conflitos para resolver à mão. | Apoio |
| S2 | Regras de prioridade claras. | Decisões vistas como injustas. | Positivo: melhor uso das salas. | Apoio |
| S3 | Reservar rapidamente. | Perder a reserva sem aviso. | Positivo: reservas mais rápidas. | Apoio |
| S4 | Ver salas livres e cancelar facilmente. | Serem sempre preteridos. | Misto: mais acesso às salas, mas podem perder reservas para usos prioritários. | Apoio com reservas |
| S5 | Sistema simples e seguro. | Código gerado por IA difícil de manter. | Negativo: mais um sistema para manter. | Possível resistência |
| S6 | Uso de recursos dentro do contratado. | Picos de utilização. | Neutro. | Neutro |
 
## 2.4 Gestão dos conflitos principais
 
| Conflito | Stakeholders | Proposta |
|----------|--------------|----------|
| Docente e estudante querem a mesma sala no mesmo horário. | S3, S4 | Aplicar a prioridade dos docentes sobre os estudantes, avisar o estudante que perde a reserva e sugerir outra sala livre. |
| Serviços Académicos precisam de uma sala já reservada (aula de reposição, exame). | S1, S3, S4 | Definir uma ordem de prioridades (exames, aulas, reuniões, eventos, estudo), notificar quem perde a reserva e sugerir alternativa. |
| Estudantes sentem que são sempre preteridos. | S4, S2 | Publicar as regras de prioridade no sistema e reservar alguns horários ou salas só para estudo. |
| Receio de código gerado por IA difícil de manter. | S5, equipa | Rever todo o código gerado, documentá-lo e incluir testes antes de cada entrega. |
| Picos de utilização acima do contratado. | S5, S6 | Medir a utilização no início do semestre e ajustar o plano de alojamento se for preciso. |
 
## 2.5 Plano de envolvimento
 
| Estratégia | Stakeholders | Formato | Frequência |
|------------|--------------|---------|------------|
| Gerir de perto | S1 | Reuniões e validação de requisitos | Semanal |
| Manter satisfeito | S2, S5 | Relatórios e documentação | Mensal ou quando necessário |
| Manter informado | S3, S4 | Testes de utilização e avisos | A cada entrega |
| Monitorizar | S6 | Email | Quando necessário |
