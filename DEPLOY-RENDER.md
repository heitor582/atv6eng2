# Preparação para o Render

## Frontend (Static Site)

- Root Directory: `frontend`
- Build Command: `npm ci && npm run build`
- Publish Directory: `build`
- Variável de ambiente: `REACT_APP_API_URL=https://SEU-BACKEND.onrender.com/api`
- Rewrite: origem `/*`, destino `/index.html` (para as rotas React).

O Axios já lê `REACT_APP_API_URL`. Ela é pública e incorporada durante o build; mudar seu valor exige novo build. Configure-a no Render antes de compilar. Não inclua credenciais nela.

Para build local, defina a variável no terminal ou copie `frontend/.env.example` para `frontend/.env.production.local` e preencha a URL real. Depois, dentro de frontend:

```sh
npm ci
npm run build
```

Sem essa variável, o build utiliza `/api`, adequado ao proxy do Docker/Nginx na mesma origem. Em um Static Site separado do backend, configure a URL completa antes do build. O build local desta preparação foi gerado com `/api`, pois a variável não estava definida no ambiente.

## Backend (Web Service Docker)

- Root Directory: `backend`
- Dockerfile: `Dockerfile` (contexto: pasta backend)
- Health Check Path: `/api/autores`
- Porta: o Spring lê `PORT` automaticamente; sem ela usa 8080.
- A imagem usa Java 17 e limita o heap a 300 MB. Esse limite não representa toda a memória do processo.

O Dockerfile faz o build Maven em uma etapa e copia o JAR para a imagem de execução. A imagem não foi construída localmente nesta preparação.

## Banco PostgreSQL

O projeto usa PostgreSQL e precisa de um banco separado. Configure no painel do backend os valores fornecidos pelo serviço de banco:

| Variável | Valor |
| --- | --- |
| `DB_HOST` | Host do PostgreSQL; use o host interno quando acessível pelo backend |
| `DB_PORT` | Porta do PostgreSQL (normalmente 5432) |
| `DB_NAME` | Nome do banco criado (ex.: biblioteca_db) |
| `DB_USER` | Usuário fornecido pelo banco |
| `DB_PASSWORD` | Senha fornecida pelo banco |

Opcionalmente, `DB_URL` substitui host, porta e nome. Seu formato é `jdbc:postgresql://host:5432/biblioteca_db`, com usuário e senha nas variáveis separadas. Não cole uma URL `postgresql://usuario:senha@host/...` diretamente em DB_URL.

`backend/.env.example` é somente um modelo: o Spring Boot não carrega esse arquivo automaticamente. Configure as variáveis no painel do Render ou exporte-as no shell local.

As tabelas `autores` e `livros` são criadas/atualizadas pelo Hibernate (`ddl-auto=update`) ao conectar. Não é necessário importar SQL para este laboratório. O banco e o usuário precisam existir antes de iniciar o backend. O Docker Compose continua usando PostgreSQL 15 e `DB_URL` como antes.

## Escopo desta preparação

Foram preparados arquivos e build local. Nenhum banco/serviço foi criado no Render, nenhum deploy hook foi acionado e nenhum container foi executado. O workflow de CI existente foi preservado.
