# Páginas — Plataforma de Registro e Compartilhamento de Leituras

<p align="center">
  <img src="imagens/logo.svg" alt="Logo Páginas" width="220" />
</p>

## Sobre o Sistema

O **Páginas** (`pds-trabalho-grupo-17`) é uma aplicação web desenvolvida para leitores que desejam registrar, organizar, avaliar e compartilhar suas experiências de leitura de forma simples, limpa e direta.

Inspirado na proposta conceitual do *Letterboxd* adaptada ao universo literário, o sistema permite ao usuário:

- **Pesquisar livros** em tempo real integrados à **Google Books API**, com sugestões instantâneas de títulos e autores;
- **Organizar sua biblioteca pessoal**, classificando obras por status de leitura (*Quero ler*, *Lendo*, *Lido* e *Abandonado*);
- **Avaliar livros lidos** em uma escala de **0,5 a 5,0 estrelas** (com suporte a meias estrelas);
- **Escrever, editar e gerenciar resenhas**, incluindo marcação e ocultação automática de *spoilers*;
- **Acompanhar um Diário de Leitura (Histórico)** gerado automaticamente em ordem cronológica com todas as movimentações da estante;
- **Explorar a comunidade de leitores** e visitar **perfis públicos** (com estatísticas de leitura, nota média, livros em destaque, estante filtrável e resenhas), além de personalizar o próprio perfil (nome, `@username` e foto de perfil).

---

## Motivação

A motivação para criar o **Páginas** nasceu da insatisfação pessoal com as plataformas tradicionais de acompanhamento de leitura disponíveis atualmente, como *Skoob* e *Goodreads*.

Na prática, muitas dessas ferramentas acabam se tornando excessivamente carregadas ao tentar gamificar excessivamente a leitura ou se transformar em vitrines e lojas de livros para se sustentar. Nesse processo, a experiência essencial — simplesmente adicionar um livro, consultar a própria estante, registrar impressões e atribuir notas — passa a parecer secundária em meio a anúncios, links de compra e excesso de elementos visuais.

Como leitor assíduo, o objetivo foi construir um espaço agradável, descomplicado e focado na experiência literária, onde guardar o que já foi lido, dar notas e ler opiniões de outros leitores fossem o centro da aplicação.

---

## Visão Geral das Tecnologias

| Camada | Tecnologias Utilizadas |
|---|---|
| **Frontend** | React 19, JavaScript, React Router DOM, Vite, CSS |
| **Backend** | Python, FastAPI, SQLAlchemy, Pydantic, Alembic |
| **Banco de Dados** | PostgreSQL (`psycopg`) |
| **Autenticação e Segurança** | JWT (`PyJWT` / HS256) e Hash de Senhas com Argon2 (`pwdlib` / `argon2-cffi`) |
| **Integração Externa** | Google Books API via `httpx` |
| **Testes Automatizados** | `pytest`, FastAPI `TestClient` e SQLite em memória |

---

## Telas do Sistema

### 1. Pesquisa de Livros e Sugestões Instantâneas

![Tela inicial — Pesquisa de livros](imagens/tela-inicial.png)

*Tela inicial (`/`) com campo de busca integrada à Google Books API para pesquisar por título ou autor e visualizar sugestões instantâneas.*

### 2. Minha Biblioteca, Avaliação por Estrelas e Resenhas

![Minha Biblioteca — Estante pessoal com filtros e notas](imagens/minha-biblioteca.png)

*Estante pessoal (`/biblioteca`) com resumo quantitativo (total na estante, lidos, lendo e nota média), filtros por status de leitura, notas em estrelas e indicador de resenha em cada capa.*

### 3. Diário de Leitura (Histórico Cronológico)

![Diário de leitura — Histórico cronológico de atividades](imagens/historico.png)

*Diário de leitura (`/historico`) agrupado por mês, registrando automaticamente adições à estante, mudanças de status, avaliações em meias estrelas e resenhas publicadas.*

### 4. Comunidade de Leitores e Perfis Públicos

![Comunidade de leitores — Busca por nome ou @username](imagens/comunidade-de-leitores.png)

*Página de descoberta da comunidade (`/leitores`), permitindo buscar leitores por nome ou `@username`, consultar contadores de leitura e acessar seus perfis públicos.*

---

## Navegação da Documentação

- **[Requisitos](Requisitos):** Histórias de usuário, status de entrega, regras de negócio e requisitos não-funcionais.
- **[Gestão do Projeto](Gestao-do-Projeto):** Metodologia, papéis, números das sprints, análise de transbordos e comparação entre backlog inicial e final.
- **[Análise e Projeto do Software](Analise-e-Projeto-do-Software):** Evolução arquitetural, refatoração orientada a objetos, diagramas UML/arquitetura e propriedades de projeto com trechos reais de código.
- **[Conclusão](Conclusao):** Lições aprendidas em engenharia de software, dificuldades enfrentadas e melhorias futuras.
