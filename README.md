# Comes&Bebes

**Acesse: [comesibebes.com.br](https://comesibebes.com.br/)**

O Comes&Bebes é uma rede social voltada ao compartilhamento de comidas e receitas. A aplicação permite publicar receitas, explorar o feed, buscar publicações, reagir, salvar conteúdos, acompanhar perfis e realizar a moderação da comunidade.

O projeto está organizado como um monorepo, reunindo a aplicação web, a API e um serviço responsável pela validação de imagens.

## Estrutura

```text
ComesBebes/
├── frontend/   # Aplicação web
├── backend/    # API e validador de imagens
├── infra/      # Terraform da produção na Azure
└── docs/       # Planejamento e telas
```

## Tecnologias

### Frontend

- Vue 3 e TypeScript;
- Vite;
- Vue Router e Pinia;
- TanStack Vue Query e Axios;
- Orval para geração do cliente a partir do contrato OpenAPI;
- Vitest, Vue Test Utils e Playwright para testes;
- MSW para simulação da API durante o desenvolvimento.

### Backend

- Java 25 e Spring Boot 4;
- Spring Web, Spring Data JPA e Spring Security;
- autenticação com JWT;
- PostgreSQL e Flyway;
- OpenAPI/Swagger;
- Maven;
- Docker e Docker Compose.

### Validação de imagens

- Python 3.12;
- FastAPI;
- PyTorch, Transformers e modelos do Hugging Face;
- Pillow para processamento de imagens.

## Rodando para desenvolvimento

Para usar o aplicativo, basta acessar o site. Os passos abaixo são para quem quer alterar o código.

### Frontend
Requer Node.js 22.18 ou superior.

```bash
cd frontend
npm ci
cp .env.example .env.local
npm run dev
```

O endereço da API fica em `VITE_API_BASE_URL`, no `.env.local`.

### Backend
Requer JDK 25, Maven, Docker e um PostgreSQL. A configuração está em [backend/README.md](backend/README.md).

> Credenciais e configurações locais ficam em arquivos `.env`, que não são versionados.
