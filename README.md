### Olá, sou o Bruno 👋

Desenvolvedor **Backend .NET** com mais de 8 anos na área de software (quase 7 como desenvolvedor), em sistemas corporativos: APIs REST, integrações, SQL Server/Oracle e performance.

**No trabalho, já:**

- baixei de cerca de 6 min para cerca de 3 s a consulta de uma grid de dados, reestruturando a stored procedure
- reduzi em cerca de 40% o tempo de processamento em lote de um ERP
- deixei um processamento de imagens cerca de 3x mais rápido, com paralelismo em C# e Python

### Projetos

**[dotnet-order-saga](https://github.com/brunoSaliba/dotnet-order-saga)**: pedidos de uma loja fictícia em três serviços .NET 10 que conversam por RabbitMQ.

- Saga com compensação, outbox transacional e consumidores idempotentes
- Um [teste de caos](https://github.com/brunoSaliba/dotnet-order-saga#teste-de-caos) derruba o serviço de pagamento e o RabbitMQ com pedidos chegando: em 6 execuções medidas, com mais de 500 pedidos cada, nenhum pedido perdido e nenhuma cobrança em dobro
- Wolverine, EF Core, PostgreSQL, Polly, OpenTelemetry, Grafana, Testcontainers e Kubernetes local (kind)

**[dotnet-rag-api](https://github.com/brunoSaliba/dotnet-rag-api)**: API RAG em .NET 10 que responde perguntas sobre PDFs citando documento e página, ou diz "não sei" quando os documentos não sustentam a resposta.

- ASP.NET Core, Microsoft.Extensions.AI, EF Core + pgvector e testes de integração com Testcontainers
- CI com CodeQL, Trivy e gitleaks, e deploy numa VPS atrás de NGINX

**[ai-project-template](https://github.com/brunoSaliba/ai-project-template)**: protocolo de governança para desenvolver com agentes de IA, com aprovação humana do plano e do merge, threat modeling e validação no CI. Usei nos dois projetos acima.

### Stack

- **Backend:** C#, .NET, ASP.NET Core, APIs REST, RabbitMQ, Python (FastAPI)
- **Dados:** SQL Server, Oracle, PostgreSQL, EF Core, NHibernate, Dapper
- **Testes e entrega:** xUnit, Testcontainers, Docker, GitHub Actions, Azure

🔗 [LinkedIn](https://www.linkedin.com/in/bruno-saliba/)
