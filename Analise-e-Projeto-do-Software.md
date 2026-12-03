# Análise e Projeto do Software

Esta seção descreve a arquitetura desenhada para o **Páginas**, a evolução provocada pela refatoração orientada a objetos na Sprint 3, os componentes/módulos do sistema (com diagramas UML e arquiteturais) e as principais propriedades de projeto aplicadas, justificadas com trechos reais do código-fonte.

---

## 1. Projeto Arquitetural

O sistema adota uma arquitetura **Cliente-Servidor desacoplada**, composta por:

1. **Frontend (SPA):** aplicação em **React + Vite**, responsável pela experiência do usuário, roteamento de páginas, controle de estado e comunicação assíncrona com a API via `fetch` + JWT armazenado em `sessionStorage`.
2. **Backend (API REST em Camadas Orientadas a Objetos):** aplicação em **Python + FastAPI**, cuja organização foi **refatorada na Sprint 3** para aproximar-se do modelo arquitetural consagrado pelo **Spring Boot**, respeitando as características idiomáticas do Python:
   - **Camada de Apresentação (`routers` + `schemas`):** recebe requisições HTTP, valida entrada/saída com Pydantic, invoca os serviços e traduz exceções de domínio em códigos HTTP semânticos.
   - **Camada de Aplicação / Negócio (`services`):** orquestra casos de uso, regras de negócio e coordenação entre repositórios e serviços auxiliares (como o registro automático de eventos no histórico).
   - **Camada de Domínio (`models` + `core/exceptions`):** entidades SQLAlchemy enriquecidas com métodos de fábrica (`criar`), normalizações e validação de invariantes de domínio.
   - **Camada de Persistência (`repositories`):** encapsula todas as consultas e transações com o banco relacional PostgreSQL via SQLAlchemy ORM.
   - **Camada de Integração (`integrations`):** isola a comunicação HTTP com a **Google Books API** (`GoogleBooksClient`), protegendo o restante do sistema contra detalhes da API externa.
   - **Infraestrutura Transversal (`core`):** centraliza configuração de ambiente (`Settings`), conexão com o banco, segurança (`PasswordHasher` e `TokenService`) e injeção de dependências (`dependencies.py`).

### Por que a refatoração foi necessária?

Nas duas primeiras sprints, o backend seguia uma abordagem mais **procedural**, concentrando validações, consultas ao banco e regras diretamente junto às rotas CRUD. Na **Sprint 3**, ao alinhar o projeto aos requisitos de Orientação a Objetos da disciplina e observar que o aumento de entidades (biblioteca, avaliações, resenhas, histórico e perfis) tornaria o código fortemente acoplado e difícil de evoluir, toda a base foi refatorada para a arquitetura em camadas abaixo.

### Diagrama de Arquitetura Geral

```mermaid
flowchart TB
    Usuario["Leitor (Navegador Web)"]

    subgraph Frontend["Frontend SPA - React + Vite (porta 5173)"]
        Pages["Paginas (Pesquisa, Biblioteca, Diario, Leitores, Perfil, Auth)"]
        Components["Componentes Reutilizaveis (Cabecalho, AvaliacaoEstrelas, SecaoResenhasLivro)"]
        Utils["Utilitarios (formatadores.js / API_URL)"]
        Pages --> Components
        Pages --> Utils
    end

    subgraph Backend["Backend REST API - FastAPI (porta 8000)"]
        Routers["Camada HTTP (routers + schemas Pydantic)"]
        Services["Camada de Servicos (services)"]
        Domain["Modelo de Dominio (models + core/exceptions)"]
        Repos["Camada de Repositorios (repositories)"]
        Integration["Camada de Integracao (GoogleBooksClient)"]
        Core["Infraestrutura (core: config, database, security, dependencies)"]

        Routers --> Services
        Services --> Domain
        Services --> Repos
        Services --> Integration
        Repos --> Domain
        Core -.-> Routers
        Core -.-> Services
        Core -.-> Repos
    end

    DB[("PostgreSQL - Banco pds_grupo17 (porta 5432)")]
    GBooks["Google Books API (HTTPS Externo)"]

    Usuario --> Frontend
    Frontend -- "HTTP / JSON + Bearer JWT" --> Routers
    Repos -- "SQLAlchemy ORM / psycopg" --> DB
    Integration -- "HTTPX GET /volumes" --> GBooks
```

### Fluxo de Execução (Diagrama de Sequência — Avaliar Livro Lido)

O diagrama abaixo ilustra como as camadas colaboram em um caso de uso real (`PUT /biblioteca/{usuario_livro_id}/avaliacao`):

```mermaid
sequenceDiagram
    actor Leitor
    participant UI as MinhaBiblioteca (React)
    participant Router as routers/biblioteca.py
    participant Service as AvaliacaoService
    participant ULRepo as UsuarioLivroRepository
    participant Domain as Leitura (Model)
    participant LRepo as LeituraRepository
    participant Hist as HistoricoService
    participant DB as PostgreSQL

    Leitor->>UI: Seleciona nota (ex.: 4,5 estrelas)
    UI->>Router: PUT /biblioteca/{id}/avaliacao (JWT + nota)
    Router->>Service: avaliar_livro(usuario_id, item_id, nota)
    Service->>ULRepo: buscar_por_id_e_usuario(item_id, usuario_id)
    ULRepo->>DB: SELECT usuarios_livros
    DB-->>ULRepo: item (UsuarioLivro)
    ULRepo-->>Service: item
    Note over Service: Verifica se status == LIDO
    Service->>LRepo: buscar_ultima_por_usuario_livro(item.id)
    LRepo->>DB: SELECT leituras ORDER BY data_criacao DESC
    DB-->>LRepo: leitura_existente ou None
    Service->>Domain: Leitura.criar(...) ou atualizar_nota(nota)
    Note over Domain: Valida intervalo 0,5..5,0 e passo 0,5
    Service->>LRepo: criar/atualizar(leitura)
    LRepo->>DB: INSERT / UPDATE leituras
    Service->>Hist: registrar_avaliacao(item, nota)
    Hist->>DB: INSERT historico_leitura
    Service-->>Router: leitura_salva
    Router-->>UI: HTTP 200 (AvaliacaoResponse JSON)
    UI-->>Leitor: Atualiza nota e exibe confirmacao
```

---

## 2. Projeto de Componentes (Módulos)

### Organização Modular do Sistema

| Módulo / Pacote | Responsabilidade Principal | Principais Arquivos |
|---|---|---|
| `backend/routers` | Exposição dos endpoints REST, autenticação via `Depends(get_usuario_atual)` e mapeamento de erros para HTTP | `usuarios.py`, `livros.py`, `biblioteca.py`, `resenhas.py`, `historico.py`, `perfis.py` |
| `backend/schemas` | Contratos de entrada e saída (DTOs) com validação Pydantic e conversão `from_entity()` | `usuario.py`, `livro.py`, `biblioteca.py`, `avaliacao.py`, `resenha.py`, `historico.py`, `perfil.py` |
| `backend/services` | Regras de negócio e orquestração dos casos de uso | `usuario_service.py`, `livro_service.py`, `biblioteca_service.py`, `avaliacao_service.py`, `resenha_service.py`, `historico_service.py`, `perfil_service.py` |
| `backend/repositories` | Consultas SQLAlchemy, *eager loading* (`joinedload`/`selectinload`) e persistência | `usuario_repository.py`, `livro_repository.py`, `usuario_livro_repository.py`, `leitura_repository.py`, `resenha_repository.py`, `historico_repository.py` |
| `backend/models` | Entidades ORM com regras e validações de domínio encapsuladas | `usuario.py`, `livro.py`, `usuario_livro.py`, `leitura.py`, `resenha.py`, `historico_leitura.py` |
| `backend/integrations` | Adaptador HTTP para comunicação externa | `google_books_client.py` |
| `backend/core` | Configurações, sessão BD, Argon2/JWT, exceções de domínio e container de DI | `config.py`, `database.py`, `security.py`, `exceptions.py`, `dependencies.py` |
| `backend/migrations` | Controle evolutivo do esquema do banco de dados | `env.py`, scripts de versão Alembic |
| `backend/tests` | Testes automatizados de integração com SQLite em memória | `conftest.py`, `test_usuarios.py`, `test_livros.py`, `test_biblioteca.py`, `test_avaliacoes.py`, `test_resenhas.py`, `test_historico.py`, `test_perfis.py` |
| `frontend/src/pages` | Telas principais roteadas pelo React Router | `PesquisaLivros.jsx`, `Login.jsx`, `Cadastro.jsx`, `MinhaBiblioteca.jsx`, `HistoricoLeitura.jsx`, `Leitores.jsx`, `PerfilPublico.jsx` |
| `frontend/src/components` | Componentes reutilizáveis de interface | `Cabecalho.jsx`, `AvaliacaoEstrelas.jsx`, `SecaoResenhasLivro.jsx` |
| `frontend/src/utils` | Funções compartilhadas de formatação e endpoint base | `formatadores.js` |

### Diagrama UML de Componentes / Pacotes (Backend)

```mermaid
flowchart LR
    subgraph Presentation["Pacote Apresentacao"]
        R_Usu["routers.usuarios"]
        R_Liv["routers.livros"]
        R_Bib["routers.biblioteca"]
        R_Res["routers.resenhas"]
        R_His["routers.historico"]
        R_Per["routers.perfis"]
        Sch["schemas (DTOs Pydantic)"]
    end

    subgraph Application["Pacote Servicos"]
        S_Usu["UsuarioService"]
        S_Liv["LivroService"]
        S_Bib["BibliotecaService"]
        S_Ava["AvaliacaoService"]
        S_Res["ResenhaService"]
        S_His["HistoricoService"]
        S_Per["PerfilService"]
    end

    subgraph Data["Pacote Persistencia e Integracao"]
        Repo_U["UsuarioRepository"]
        Repo_L["LivroRepository"]
        Repo_UL["UsuarioLivroRepository"]
        Repo_Le["LeituraRepository"]
        Repo_Re["ResenhaRepository"]
        Repo_Hi["HistoricoRepository"]
        GB["GoogleBooksClient"]
    end

    subgraph CorePkg["Pacote Core e Dominio"]
        Mod["models (Entidades)"]
        Sec["core.security (Argon2 / JWT)"]
        Exc["core.exceptions (ErroDominio)"]
        Dep["core.dependencies (DI)"]
    end

    R_Usu --> S_Usu
    R_Liv --> S_Liv
    R_Bib --> S_Bib
    R_Bib --> S_Ava
    R_Res --> S_Res
    R_His --> S_His
    R_Per --> S_Per

    S_Usu --> Repo_U
    S_Usu --> Sec
    S_Liv --> GB
    S_Bib --> Repo_L
    S_Bib --> Repo_UL
    S_Bib --> Repo_Le
    S_Bib --> S_His
    S_Ava --> Repo_UL
    S_Ava --> Repo_Le
    S_Ava --> S_His
    S_Res --> Repo_UL
    S_Res --> Repo_Le
    S_Res --> Repo_Re
    S_Res --> S_His
    S_His --> Repo_Hi
    S_Per --> Repo_U
    S_Per --> Repo_UL
    S_Per --> Repo_Re

    Presentation --> Sch
    Data --> Mod
    Application --> Exc
    Dep -.-> Presentation
```

### Diagrama UML de Classes (Modelo de Domínio)

```mermaid
classDiagram
    class StatusLeitura {
        <<enumeration>>
        QUERO_LER
        LENDO
        LIDO
        ABANDONADO
    }

    class TipoEventoHistorico {
        <<enumeration>>
        ADICIONADO
        STATUS_ALTERADO
        AVALIADO
        RESENHADO
    }

    class Usuario {
        +int id
        +str nome
        +str username
        +str foto_perfil
        +str email
        +str senha_hash
        +datetime data_criacao
        +criar(nome, email, senha_hash, username) Usuario
        +atualizar_perfil(nome, username, foto_perfil) void
        +verificar_senha(senha, hasher) bool
        +normalizar_username(username) str
        +normalizar_foto_perfil(foto_perfil) str
    }

    class Livro {
        +int id
        +str google_books_id
        +str titulo
        +str autores
        +str editora
        +str data_publicacao
        +str isbn
        +str descricao
        +str capa
        +datetime data_criacao
        +criar(google_books_id, titulo, ...) Livro
        +normalizar_autores(autores) str
        +lista_autores() list~str~
    }

    class UsuarioLivro {
        +int id
        +int usuario_id
        +int livro_id
        +str status
        +datetime data_adicao
        +criar(usuario_id, livro_id, status) UsuarioLivro
        +atualizar_status(novo_status) void
        +obter_nota_atual() float
        +obter_ultima_resenha() Resenha
    }

    class Leitura {
        +int id
        +int usuario_livro_id
        +float nota
        +date data_inicio
        +date data_termino
        +datetime data_criacao
        +datetime data_atualizacao
        +criar(usuario_livro_id, nota, data_inicio, data_termino) Leitura
        +validar_nota(nota) float
        +validar_datas(data_inicio, data_termino) void
        +atualizar_nota(nova_nota) void
        +atualizar_datas(data_inicio, data_termino) void
    }

    class Resenha {
        +int id
        +int usuario_livro_id
        +int leitura_id
        +str texto
        +bool contem_spoiler
        +datetime data_criacao
        +datetime data_atualizacao
        +criar(usuario_livro_id, texto, contem_spoiler, leitura_id) Resenha
        +validar_texto(texto) str
        +atualizar(novo_texto, contem_spoiler) void
    }

    class EventoHistorico {
        +int id
        +int usuario_id
        +int usuario_livro_id
        +int livro_id
        +str tipo_evento
        +str status_novo
        +float nota
        +str descricao
        +datetime data_evento
        +criar(usuario_id, usuario_livro_id, livro_id, tipo_evento, descricao, ...) EventoHistorico
        +validar_tipo_evento(tipo_evento) TipoEventoHistorico
    }

    Usuario "1" --> "0..*" UsuarioLivro : possui na estante
    Livro "1" --> "0..*" UsuarioLivro : referenciado em
    UsuarioLivro "1" --> "0..*" Leitura : registra
    UsuarioLivro "1" --> "0..*" Resenha : recebe
    Leitura "0..1" <-- "0..*" Resenha : associada a
    UsuarioLivro "1" --> "0..*" EventoHistorico : gera eventos
    Usuario "1" --> "0..*" EventoHistorico : acompanha
    UsuarioLivro ..> StatusLeitura : usa
    EventoHistorico ..> TipoEventoHistorico : usa
```

### Diagrama de Implantação (Ambiente Local de Execução)

```mermaid
flowchart LR
    subgraph Cliente["Dispositivo do Usuario"]
        Browser["Navegador Web (HTML / CSS / React SPA)"]
    end

    subgraph DevServer["Servidor Frontend (Node.js)"]
        Vite["Vite Dev Server (localhost:5173)"]
    end

    subgraph AppServer["Servidor de Aplicacao (Python)"]
        Uvicorn["Uvicorn ASGI + FastAPI (127.0.0.1:8000)"]
    end

    subgraph DataServer["Servidor de Banco de Dados"]
        PG[("PostgreSQL 5432 - pds_grupo17")]
    end

    subgraph External["Servico Externo"]
        Google["Google Books REST API (HTTPS)"]
    end

    Browser -- "Carrega SPA" --> Vite
    Browser -- "REST JSON + JWT" --> Uvicorn
    Uvicorn -- "SQL / psycopg" --> PG
    Uvicorn -- "HTTPS / httpx" --> Google
```

---

## 3. Propriedades de Projeto Aplicadas

A refatoração orientada a objetos permitiu consolidar propriedades fundamentais de projeto de software (incluindo princípios **SOLID**). Abaixo estão quatro propriedades evidenciadas diretamente no código do **Páginas**:

### 3.1. Alta Coesão e Princípio da Responsabilidade Única (SRP)

Cada classe possui uma única responsabilidade bem delimitada. Em `backend/core/security.py`, por exemplo, o hashing de senhas (`PasswordHasher`) e a manipulação de tokens JWT (`TokenService`) foram isolados em classes distintas assim, trocar o algoritmo de hash ou a biblioteca JWT não impacta o serviço de usuários:

```python
# backend/core/security.py
class PasswordHasher:
    """Encapsula a geração e verificação de hash de senhas com Argon2."""

    def __init__(self) -> None:
        self._hasher = PasswordHash.recommended()

    def gerar_hash(self, senha: str) -> str:
        return self._hasher.hash(senha)

    def verificar(self, senha: str, senha_hash: str) -> bool:
        return self._hasher.verify(senha, senha_hash)
```

Da mesma forma, `GoogleBooksClient` (`backend/integrations/google_books_client.py`) concentra exclusivamente a comunicação HTTP, tratamento de *timeouts* e mapeamento de ISBN/volumes da API externa, sem vazar detalhes de `httpx` para `LivroService`.

---

### 3.2. Encapsulamento e Modelo de Domínio Rico

Em vez de tratar os *models* apenas como estruturas anêmicas de dados e espalhar validações em múltiplos arquivos, as entidades protegem suas próprias invariantes por meio de métodos de fábrica (`criar`) e métodos de validação/comportamento. Em `backend/models/leitura.py`, a regra de notas entre `0,5` e `5,0` (em passos de `0,5`) e a consistência entre datas ficam encapsuladas na própria classe `Leitura`:

```python
# backend/models/leitura.py
class Leitura(Base):
    __tablename__ = "leituras"
    NOTA_MINIMA = 0.5
    NOTA_MAXIMA = 5.0

    @classmethod
    def validar_nota(cls, nota: float) -> float:
        if isinstance(nota, bool) or not isinstance(nota, (int, float)):
            raise ValueError("A nota deve ser um número entre 0,5 e 5,0.")

        nota_float = float(nota)
        if nota_float < cls.NOTA_MINIMA or nota_float > cls.NOTA_MAXIMA:
            raise ValueError("A nota deve estar entre 0,5 e 5,0.")

        if not (nota_float * 2).is_integer():
            raise ValueError("A nota deve variar em intervalos de 0,5.")

        return nota_float
```

O mesmo padrão aparece em `Usuario` (`normalizar_username`, `normalizar_foto_perfil`, `verificar_senha`), `Resenha` (`validar_texto`, `atualizar`) e `UsuarioLivro` (`validar_status`, `obter_nota_atual`).

---

### 3.3. Baixo Acoplamento e Injeção / Inversão de Dependências (DIP)

Nenhum serviço instancia diretamente repositórios ou clientes HTTP concretos. Todas as dependências são recebidas via construtor e compostas em `backend/core/dependencies.py` por meio do mecanismo `Depends` do FastAPI:

```python
# backend/core/dependencies.py
def get_biblioteca_service(
    livro_repository: LivroRepository = Depends(get_livro_repository),
    usuario_livro_repository: UsuarioLivroRepository = Depends(
        get_usuario_livro_repository
    ),
    leitura_repository: LeituraRepository = Depends(get_leitura_repository),
    historico_service: HistoricoService = Depends(get_historico_service),
) -> BibliotecaService:
    return BibliotecaService(
        livro_repository=livro_repository,
        usuario_livro_repository=usuario_livro_repository,
        leitura_repository=leitura_repository,
        historico_service=historico_service,
    )
```

O ganho prático desse baixo acoplamento fica evidente nos testes automatizados: em `backend/tests/test_livros.py`, basta substituir `get_google_books_client` por uma classe *fake* via `app.dependency_overrides` para testar sucesso e falhas `502` sem depender da internet:

```python
# backend/tests/test_livros.py
class FakeGoogleBooksClientErro:
    def buscar_volumes(self, termo: str, max_resultados: int = 10) -> dict:
        raise ErroIntegracaoExternaError(
            "Não foi possível conectar à Google Books API."
        )

def test_pesquisar_livros_com_erro_na_api(client):
    app.dependency_overrides[get_google_books_client] = (
        lambda: FakeGoogleBooksClientErro()
    )
    resposta = client.get("/livros/pesquisa", params={"termo": "Harry Potter"})
    assert resposta.status_code == 502
```

---

### 3.4. Separação de Responsabilidades no Tratamento de Erros

Os serviços nunca lançam `HTTPException` diretamente eles desconhecem o protocolo HTTP e sinalizam violações de regra de negócio por meio de uma hierarquia própria de exceções de domínio (`ErroDominio` em `backend/core/exceptions.py`). Apenas os roteadores traduzem cada exceção para o status HTTP adequado:

```python
# backend/routers/biblioteca.py
try:
    return avaliacao_service.avaliar_livro(
        usuario_id=usuario_atual.id,
        usuario_livro_id=usuario_livro_id,
        nota=dados.nota,
        data_inicio=dados.data_inicio,
        data_termino=dados.data_termino,
    )
except LivroNaoEncontradoNaBibliotecaError as erro:
    raise HTTPException(
        status_code=status.HTTP_404_NOT_FOUND,
        detail=erro.mensagem,
    )
except (LivroNaoLidoError, NotaInvalidaError) as erro:
    raise HTTPException(
        status_code=status.HTTP_400_BAD_REQUEST,
        detail=erro.mensagem,
    )
```

Isso mantém a lógica de negócio reutilizável, legível e independente de framework web.
