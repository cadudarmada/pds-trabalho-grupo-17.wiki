# Gestão do Projeto

Esta seção documenta o processo de desenvolvimento adotado no **Páginas**, a organização das sprints, os papéis assumidos, os indicadores extraídos do Jira, os transbordos ocorridos e a comparação entre o backlog planejado e o executado.

---

## 1. Metodologia Utilizada

O desenvolvimento seguiu uma adaptação do framework **Scrum** para o contexto acadêmico e individual, combinando planejamento iterativo em sprints curtas com gestão visual de tarefas no **Jira** e versionamento de código no **GitHub**.

Na prática, o fluxo funcionou da seguinte forma:

- **Planejamento (Sprint Planning):** no início de cada sprint, as histórias de usuário e subtarefas eram selecionadas e priorizadas com base no backlog do produto e nas entregas/orientações definidas pela professora da disciplina.
- **Execução e Testes:** desenvolvimento incremental (banco de dados → backend + testes automatizados em `pytest` → frontend), acompanhado de testes manuais contínuos durante a implementação.
- **Revisão (Sprint Review):** ao final de cada semana, o incremento entregue era validado funcionalmente incluindo **testes exploratórios com familiares** para avaliar a usabilidade do sistema sob a ótica de outros usuários.

---

## 2. Integrantes e Papéis Assumidos

O projeto (registrado como **Grupo 17**) foi desenvolvido integralmente por **um único integrante**, que acumulou os papéis necessários ao ciclo ágil:

| Integrante | Papéis Assumidos | Responsabilidades no Projeto |
|---|---|---|
| **Carlos Eduardo d'Armada** | **Product Owner (PO)** | Definição da visão do produto, escrita e priorização do backlog (HU01–HU12), decisões de regra de negócio e cortes de escopo (como a adaptação da parte social). |
| **Carlos Eduardo d'Armada** | **Scrum Master / Gestão** | Planejamento das 4 sprints, organização do quadro e subtarefas no Jira e acompanhamento das entregas semanais. |
| **Carlos Eduardo d'Armada** | **Desenvolvedor Full-Stack & QA** | Modelagem do banco, arquitetura backend (FastAPI), refatoração orientada a objetos, interface frontend (React), testes automatizados (`pytest`) e condução de testes manuais. |

> **Transparência sobre o registro no Jira:** nos gráficos do Jira, uma parcela dos tickets aparece como *"Sem responsável"*. Como todo o projeto foi executado individualmente, todos esses itens também foram desenvolvidos pelo mesmo integrante a ausência de atribuição ocorreu por falha pontual na disciplina de preenchimento do Jira durante o gerenciamento do tempo.

---

## 3. Números do Projeto (Descrição Quantitativa)

Os indicadores abaixo consolidam o histórico real das sprints e os dados extraídos do relatório do Jira (gerado em **02/12/2026**):

| Indicador | Valor |
|---|---|
| **Data de Kick-off** | 02/11/2026 |
| **Data de Encerramento** | 30/11/2026 |
| **Total de Sprints** | 4 sprints |
| **Duração de cada Sprint** | 1 semana |
| **Cerimônias realizadas** | Sprint Planning (semanal) e Sprint Review (na entrega) |
| **Total de Tickets no Jira** | 58 itens (*Stories*, *Subtasks* e *Tarefas*) |
| **Tickets Concluídos** | 56 itens (~96,6%) |
| **Tickets em "A fazer" ao final** | 2 itens (Histórias `HU09` e `HU10` — seguir leitores e feed de atividades) |
| **Volume de entrega na reta final (últimos 7 dias)** | 21 tickets concluídos, 23 atualizados e 6 criados |
| **Histórias de Usuário entregues** | 9 completas + 1 parcial (de 12 originais) |
| **Suítes de Testes Automatizados (`pytest`)** | 7 módulos cobrindo usuários, livros, biblioteca, avaliações, resenhas, histórico e perfis |

### Figuras e Gráficos do Jira

![Dashboard do Jira — Métricas, distribuição de tickets, Cycle Time e Lead Time](imagens/dashboard-jira.png)

*Painel consolidado do Jira contendo o total de 58 itens (por status, tipo e responsável), tendência de criação e conclusão de tickets, Cycle Time e Lead Time ao longo das sprints.*

## 4. Transbordos de Tarefas

Houve um **transbordo relevante da Sprint 3 para a Sprint 4**: a história **HU06 — Avaliar livros** (cadastrada no Jira como *HU05 - Avaliar livros*).

### Causas do transbordo

1. **Refatoração arquitetural na Sprint 3:** inicialmente, o backend estava sendo construído de forma procedural, concentrando grande parte da lógica diretamente nos CRUDs e rotas. Ao revisar os requisitos técnicos da disciplina que exigiam aplicação de **Orientação a Objetos** e perceber que o crescimento do sistema tornaria o código difícil de manter e altamente acoplado, foi necessário pausar novas funcionalidades para refatorar toda a base do backend em camadas orientadas a objetos (inspiradas no padrão Spring Boot).
2. **Imprevisto pessoal de infraestrutura:** no meio do desenvolvimento, houve alguns dias sem acesso ao computador, o que reduziu a janela disponível para codificação e comprimiu o cronograma da Sprint 3.
3. **Execução individual:** sem divisão de tarefas entre colegas, a refatoração e o avanço de novas histórias competiram pelo mesmo tempo disponível.

Apesar do transbordo, a decisão de refatorar na Sprint 3 se mostrou acertada: na **Sprint 4**, com a arquitetura limpa e desacoplada, foi possível concluir rapidamente **Avaliações**, **Resenhas**, **Histórico de Leitura**, **Perfis Públicos** e **Edição de Perfil** (21 tickets fechados na última semana).

---

## 5. Backlog Inicial vs. Backlog Final

### Planejamento Inicial (Concepção do Projeto)

| Etapa Planejada | Histórias Previstas | Escopo Original |
|---|---|---|
| **Sprint 1** | Setup e planejamento | Definição da ideia, requisitos, escrita do backlog no Jira e configuração inicial do ambiente. |
| **Sprint 2** | HU01, HU02 e HU03 | Cadastro de usuário, login/autenticação JWT e pesquisa de livros via Google Books API. |
| **Sprint 3** | HU04, HU05 e HU06 | Adicionar livro à biblioteca, atualizar status de leitura e avaliar livros. |
| **Sprint 4** | HU07 a HU12 | Resenhas, histórico com releituras, seguir leitores, feed de atividades, perfis públicos e edição de perfil. |

### Execução Real (Backlog Final)

| Sprint | Período | Principais Entregas Efetivadas | Ajustes / Ocorrências |
|---|---|---|---|
| **Sprint 1** | 02/11 – 08/11 | Concepção do produto, organização das histórias no Jira e estrutura inicial do projeto. | Início do registro formal de tickets no Jira a partir de 04/11. |
| **Sprint 2** | 09/11 – 15/11 | **HU01** (Criar conta), **HU02** (Login JWT + Argon2) e **HU03** (Pesquisa Google Books API). | Entregue conforme planejado. |
| **Sprint 3** | 16/11 – 22/11 | **HU04** (Biblioteca pessoal), **HU05** (Status de leitura + status `ABANDONADO`) e **Refatoração Orientada a Objetos do Backend**. | **Transbordo** de **HU06 (Avaliar livros)** para a Sprint 4 devido à refatoração OO e dias sem computador. |
| **Sprint 4** | 23/11 – 30/11 | **HU06** (Avaliar livros), **HU07** (Resenhas com flag de spoiler), **HU08** (Diário de leitura — parcial quanto a releituras na UI), **HU11** (Comunidade `/leitores` e Perfis públicos) e **HU12** (Editar perfil: nome, `@username` e foto). | **Pivot de escopo:** `HU09` (Seguir leitores) e `HU10` (Feed de atividades) não foram implementadas, priorizando a entrega completa e estável da visualização/descoberta de perfis públicos. |

### O que foi planejado foi totalmente executado?

**Não integralmente — e essa redução controlada de escopo foi consciente.**

O planejamento inicial previa transformar o **Páginas** em uma rede social completa, com sistema de seguidores (`HU09`) e feed de atividades (`HU10`), além de múltiplas releituras na interface (`HU08`). Diante do prazo de 4 semanas, do desenvolvimento individual, dos dias sem computador e do investimento necessário na refatoração orientada a objetos, manter todas as funcionalidades sociais comprometeria a qualidade geral do sistema.

Como decisão de gestão de produto (PO), optou-se por **priorizar a solidez da experiência central de leitura e o caráter comunitário via perfis públicos**: qualquer pessoa pode buscar leitores por nome ou `@username`, explorar suas estantes, notas, destaques e resenhas, enquanto a arquitetura ficou limpa e preparada para receber seguidores e feed em uma evolução futura.
