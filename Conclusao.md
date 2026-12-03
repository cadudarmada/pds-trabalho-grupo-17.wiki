# Conclusão

O desenvolvimento do **Páginas** representou um ciclo completo e bastante real de concepção, planejamento, erros de percurso, refatoração, adaptação de escopo e entrega de um software funcional. Mais do que o produto final em si, o trabalho proporcionou vivência prática em engenharia de software que dificilmente seria absorvida apenas na teoria.

---

## 1. Dificuldades Encontradas

### 1.1. Escolha de Tecnologias e Desenvolvimento do Frontend
- **Backend em Python:** a decisão de usar Python + FastAPI teve o propósito de aprender e consolidar uma tecnologia utilizada no estágio atual. Apesar de exigir curva inicial na estruturação de projetos maiores com SQLAlchemy e Alembic, a parte de modelagem de banco de dados e a integração com a **Google Books API** acabaram fluindo de forma tranquila.
- **Frontend em React/CSS:** a maior barreira técnica esteve na camada visual. Sem domínio prévio de frontend, transformar as telas imaginadas em uma interface organizada e agradável exigiu bastante esforço e apoio de ferramentas de inteligência artificial para construir e ajustar componentes React e folhas de estilo CSS.

### 1.2. Trabalho Individual, Tomada de Decisões e Viés nos Testes
- **Ausência de equipe e revisão por pares:** conduzir o projeto sozinho concentrou todas as decisões técnicas e de produto em uma única visão. Sem colegas para questionar requisitos, revisar código ou apontar casos de borda, detalhes importantes acabaram passando despercebidos.
- **Viés nos testes exploratórios:** embora tenham sido feitos testes manuais contínuos inclusive convidando familiares para testar a aplicação, explicar previamente como o sistema funcionava acabou enviesando a forma como eles navegavam. Como resultado, duas lacunas relevantes só foram percebidas posteriormente:
  1. A **ausência da opção de remover um livro** já adicionado à biblioteca pessoal;
  2. A possibilidade de o usuário marcar um livro como *Lido*, atribuir uma nota e depois alterar o status para *Abandonado* ou *Quero ler*, **mantendo a nota antiga vinculada** ao livro.

### 1.3. Gestão do Tempo, Escopo e Imprevistos
- **Escopo superdimensionado:** tentar construir uma rede social completa (com seguidores, feed de atividades e múltiplas releituras) em apenas 4 semanas e de forma individual se mostrou ambicioso demais para o tempo disponível.
- **Refatoração no meio do caminho:** não observar com rigor desde o início a exigência de orientação a objetos levou a uma implementação inicial procedural, exigindo uma refatoração profunda na Sprint 3 que causou o transbordo da história de avaliação de livros para a Sprint 4.
- **Gestão do Jira e imprevisto de hardware:** houve dificuldade em manter disciplina plena no Jira (deixando vários tickets sem responsável atribuído) e, no meio do projeto, um imprevisto de ficar **alguns dias sem computador** impactou diretamente o ritmo planejado.

---

## 2. Lições Aprendidas

### Em Processo de Engenharia de Software
- **O valor do trabalho em equipe e de olhares externos:** projetos de maior porte se beneficiam enormemente da troca de ideias, revisão de código e validação independente ter alguém de fora testando sem viés evita falhas óbvias de negócio e usabilidade.
- **Planejar antes de codar e gerir escopo com realismo:** criar um software envolve muito mais do que ter uma boa ideia e começar a programar. É indispensável analisar requisitos com atenção desde o primeiro dia, dimensionar entregas de acordo com a capacidade real e saber cortar escopo no momento certo (como priorizar perfis públicos exploráveis no lugar de um feed social incompleto).
- **Resiliência diante dos erros:** em determinados momentos, diante do acúmulo de obstáculos e retrabalho, houve a vontade de desistir. Encarar a sequência de erros e más decisões iniciais como parte do processo foi decisivo para virar o jogo e consolidar um aprendizado real pela prática.

### Em Arquitetura e Desenvolvimento Técnico
- **Arquitetura pensada para crescer:** projetar o código desde o início pensando em extensibilidade e mudanças futuras reduz drasticamente o custo de manutenção quando novos requisitos surgem ou mudam.
- **Princípios SOLID na prática:** a refatoração da Sprint 3 provou concretamente por que responsabilidade única, encapsulamento, baixo acoplamento e injeção de dependências são essenciais. Depois de separar rotas, serviços, repositórios, entidades e exceções de domínio, a evolução das funcionalidades da Sprint 4 (avaliações, resenhas, histórico e perfis) tornou-se muito mais organizada, segura e fácil de testar com `pytest`.

---

## 3. Próximos Passos (Evoluções Futuras)

A arquitetura atual deixa o **Páginas** preparado para evoluir de forma incremental:

1. **Correção das lacunas identificadas nos testes:** implementar a exclusão de livros da biblioteca pessoal (`DELETE /biblioteca/{id}`) e definir regra clara para tratamento de avaliações quando o status deixar de ser *Lido*.
2. **Fluxo completo de releituras na interface:** expor o cadastro de múltiplas experiências de leitura para o mesmo livro (já suportado pela relação `1:N` na tabela `leituras`).
3. **Camada social completa (`HU09` e `HU10`):** implementar o relacionamento de seguidores entre leitores e o feed público de atividades de leitura, aproveitando a estrutura já existente de `EventoHistorico`.
