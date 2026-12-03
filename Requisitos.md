# Requisitos do Sistema

Esta seção apresenta as histórias de usuário planejadas originalmente para o **Páginas**, o status real de entrega de cada uma ao final do projeto, a comparação das regras de negócio e os requisitos não-funcionais adotados.

---

## 1. Histórias de Usuário e Status de Entrega

O planejamento original do sistema foi estruturado em **12 Histórias de Usuário (`HU01` a `HU12`)**. Abaixo estão todas elas, preservando a numeração original definida na concepção do projeto, juntamente com sua situação na versão final.

### Quadro Resumo de Entregas

| ID | História de Usuário | Entregue? | Situação | Observações |
|---|---|---|---|---|
| **HU01** | Criar conta | Sim | **Implementada** | Inclui validação de nome, e-mail único, senha (mín. 8 caracteres) e campo opcional de `@username`. |
| **HU02** | Fazer login | Sim | **Implementada** | Autenticação com senha criptografada (Argon2) e emissão/validação de token JWT (`POST /usuarios/login` e `GET /usuarios/me`). |
| **HU03** | Pesquisar livros | Sim | **Implementada** | Integração com Google Books API, acrescida de sugestões instantâneas de livros e autores (autocomplete com debounce) e modal de detalhes. |
| **HU04** | Adicionar livro à biblioteca | Sim | **Implementada** | Persistência isolada por usuário com bloqueio de duplicidade (`409 Conflict` e `UniqueConstraint`). |
| **HU05** | Atualizar status de leitura | Sim | **Implementada** | Suporta *Quero ler*, *Lendo*, *Lido* e o status adicional *Abandonado*, com filtros e registro automático de datas de início/término. |
| **HU06** | Avaliar livros | Sim | **Implementada** | Escala de 0,5 a 5,0 estrelas (intervalos de 0,5), restrita a livros marcados como *Lido*, com componente visual de meias estrelas. |
| **HU07** | Escrever resenhas | Sim | **Implementada** | CRUD completo (criar, listar, editar e excluir) restrito a livros lidos, acrescido de marcação e ocultação de *spoilers*. |
| **HU08** | Visualizar histórico de leitura | Parcialmente | **Parcialmente implementada** | Página *Diário de leitura* (`/historico`) com timeline cronológica automática (adições, status, avaliações e resenhas) e filtros. O registro de múltiplas releituras distintas do mesmo livro foi modelado no banco (`leituras` 1:N), mas não exposto na interface. |
| **HU09** | Seguir leitores | Não | **Descartada / Substituída** | Removida do escopo na Sprint 4 devido ao prazo e desenvolvimento individual; substituída pela descoberta e busca direta de leitores (`/leitores`). |
| **HU10** | Visualizar atividades de quem segue | Não | **Não implementada** | Dependia diretamente do sistema de seguidores (`HU09`) para compor o feed social de atividades. |
| **HU11** | Visualizar perfis | Sim | **Implementada** | Página de comunidade (`/leitores`) e perfil público (`/perfis/:id`) com estatísticas, nota média, top 4 destaques, estante filtrável e resenhas. |
| **HU12** | Editar perfil | Sim | **Implementada** | Edição autenticada (`PATCH /perfis/meu`) de nome, `@username` único e foto de perfil (por URL ou upload com recorte em `<canvas>`). |

**Balanço final:** das **12 histórias planejadas**, **9 foram totalmente entregues**, **1 foi entregue parcialmente** (com timeline funcional completa, faltando apenas o fluxo de releituras na UI) e **2 não foram implementadas** (funcionalidades de rede social com seguidores e feed).

---

### Detalhamento das Histórias de Usuário

- **HU01 — Criar conta:** *Como visitante, quero criar uma conta informando nome, e-mail, senha (e opcionalmente um `@username`), para ter uma identidade própria na plataforma.* **(Entregue)**
- **HU02 — Fazer login:** *Como usuário cadastrado, quero realizar login com meu e-mail e senha, para acessar minha biblioteca pessoal, avaliações, resenhas e histórico de forma autenticada.* **(Entregue)**
- **HU03 — Pesquisar livros:** *Como leitor, quero pesquisar livros por título ou autor no catálogo da Google Books API, para visualizar metadados (título, autores, editora, ano, ISBN, capa e sinopse) antes de salvá-los.* **(Entregue)**
- **HU04 — Adicionar livro à biblioteca:** *Como leitor autenticado, quero adicionar livros encontrados na pesquisa à minha biblioteca pessoal, para montar minha estante sem duplicar obras.* **(Entregue)**
- **HU05 — Atualizar status de leitura:** *Como leitor autenticado, quero atualizar o status de leitura de cada livro (Quero ler, Lendo, Lido ou Abandonado) e filtrar minha estante, para acompanhar meu progresso.* **(Entregue)**
- **HU06 — Avaliar livros:** *Como leitor autenticado, quero atribuir e atualizar notas de 0,5 a 5,0 estrelas para livros já lidos, para registrar minha opinião pessoal sobre cada obra.* **(Entregue)**
- **HU07 — Escrever resenhas:** *Como leitor autenticado, quero escrever, editar e excluir resenhas sobre livros lidos (podendo sinalizar spoilers), para registrar e compartilhar minhas impressões.* **(Entregue)**
- **HU08 — Visualizar histórico de leitura:** *Como leitor autenticado, quero consultar meu histórico cronológico de leituras e atividades na plataforma, para relembrar o que li e quando ocorreu cada registro.* **(Parcialmente entregue)**
- **HU09 — Seguir leitores:** *Como leitor, quero seguir outros perfis da plataforma, para acompanhar suas atividades de leitura.* **(Não entregue — escopo adaptado para descoberta de perfis públicos)**
- **HU10 — Visualizar atividades de quem segue:** *Como leitor, quero visualizar um feed com as atividades recentes dos leitores que sigo, para descobrir novas leituras através da comunidade.* **(Não entregue)**
- **HU11 — Visualizar perfis:** *Como usuário, quero pesquisar outros leitores e visualizar seus perfis públicos (estante, estatísticas, destaques, notas e resenhas), para conhecer seus gostos literários.* **(Entregue)**
- **HU12 — Editar perfil:** *Como leitor autenticado, quero editar meu nome, `@username` e foto de perfil, para manter minha identidade pública atualizada.* **(Entregue)**

---

## 2. Comparação das Regras de Negócio

| Regra Planejada Originalmente | Atendida na Versão Final? | Observações |
|---|---|---|
| Não duplicar a mesma obra na biblioteca pessoal | **Sim** | Garantido em nível de aplicação (`LivroJaNaBibliotecaError` → `409`) e banco (`uq_usuario_livro`). |
| Avaliação de 0,5 a 5,0 em intervalos de 0,5 | **Sim** | Validado no domínio (`Leitura.validar_nota`), no schema Pydantic, no banco (`CheckConstraint`) e no componente `AvaliacaoEstrelas`. |
| Datas de início e término opcionais | **Sim** | Colunas `data_inicio` e `data_termino` são anuláveis e preenchidas automaticamente nas transições para `LENDO` e `LIDO`. |
| Perfis públicos sem expor dados sensíveis | **Sim** | Endpoints `/perfis` e `/perfis/{id}` nunca expõem `email` ou `senha_hash`. |
| Sem mensagens privadas, comentários ou respostas em resenhas | **Sim** | Escopo respeitado conforme planejado. |
| Permitir releituras independentes do mesmo livro | **Parcialmente** | A tabela `leituras` possui relação `1:N` com `usuarios_livros`, mas `PUT /biblioteca/{id}/avaliacao` atualiza a leitura mais recente em vez de criar novas experiências pela UI. |
| Cada leitura possuir avaliação e resenha próprias | **Parcialmente** | `Resenha` possui chave estrangeira opcional para `leitura_id`, acompanhando a leitura atual, mas sem fluxo dedicado para múltiplas releituras. |
| Atividades públicas em feed social | **Não** | O histórico de leitura (`EventoHistorico`) foi implementado apenas de forma privada para o próprio leitor (`/historico`). |

> **Observações críticas identificadas após testes:** na versão final entregue, foram notadas duas lacunas de regra de negócio/usabilidade que serviram como aprendizado importante: (1) não existe funcionalidade para **remover um livro** já adicionado à biblioteca pessoal; e (2) caso o usuário marque um livro como *Lido*, atribua uma nota e depois altere o status para *Quero ler* ou *Abandonado*, a nota anteriormente registrada permanece exibida.

---

## 3. Requisitos Não-Funcionais (RNFs)

- **RNF01 — Segurança e Privacidade:**
  - Senhas jamais são armazenadas em texto puro, utilizando algoritmo **Argon2** (`pwdlib` / `argon2-cffi`).
  - Rotas privadas protegidas por **JWT (HS256)** com expiração configurável (`JWT_EXPIRE_MINUTES`) via header `Authorization: Bearer`.
  - Isolamento estrito de recursos: um usuário não pode alterar status, avaliar, editar ou excluir resenhas de itens pertencentes a outro usuário.
  - Validação da foto de perfil contra URLs maliciosas (aceita apenas `http://`, `https://` ou `data:image/...;base64,...` dentro do limite de tamanho, rejeitando esquemas como `javascript:`).
  - Endpoints públicos de perfil omitem `email` e `senha_hash`.
- **RNF02 — Manutenibilidade e Arquitetura:**
  - Backend organizado em camadas desacopladas (`routers`, `services`, `repositories`, `models`, `schemas`, `integrations`, `core`), seguindo princípios de Orientação a Objetos e SOLID.
  - Versionamento de esquema do banco de dados gerenciado por migrações **Alembic**.
- **RNF03 — Testabilidade:**
  - Cobertura das principais regras de negócio e endpoints por testes automatizados com `pytest` utilizando banco **SQLite em memória** e substituição de dependências externas (*dependency overrides*), permitindo execução rápida e isolada sem internet.
- **RNF04 — Usabilidade e Acessibilidade:**
  - Interface limpa e responsiva em React com feedback imediato de carregamento, sucesso e erro.
  - Suporte a navegação/fechamento de modais pela tecla `Escape`, atributos ARIA (`role="dialog"`, `aria-modal`, `aria-label`, `role="tablist"`), proteção visual contra *spoilers* com revelação sob demanda e recorte automático de foto de perfil no cliente (`256x256`).
- **RNF05 — Desempenho e Eficiência:**
  - Busca com *debounce* de 350 ms e cancelamento de requisições obsoletas via `AbortController`, reduzindo chamadas redundantes à Google Books API.
  - Carregamento antecipado (*eager loading*) com `joinedload` e `selectinload` nos repositórios SQLAlchemy para mitigar consultas N+1.
- **RNF06 — Confiabilidade e Tratamento de Falhas:**
  - Timeout configurável (padrão 15 s) nas requisições à Google Books API e tradução estruturada de erros externos para `HTTP 502 Bad Gateway` com mensagens amigáveis ao usuário.
