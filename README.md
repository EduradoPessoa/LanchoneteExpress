# LancheExpress – Monorepo

Este repositório agrupa o projeto **Lanchonete SaaS**, uma aplicação completa para gestão de lanchonetes, com backend em Node.js/Express + Prisma e frontend em React/Vite.

O código da aplicação em si está em [`lanchonete-saas`](./lanchonete-saas), que contém:

- `backend/` – API REST, banco de dados, autenticação, sockets, etc.
- `frontend/` – aplicação web (cardápio público, painel admin, etc.).

> Para detalhes mais profundos de domínio, arquitetura e endpoints, consulte o [README do projeto principal](./lanchonete-saas/README.md).

---

## Estrutura de Pastas

```bash
LancheExpress/
├── lanchonete-saas/
│   ├── backend/       # API REST (Express, Prisma, PostgreSQL)
│   ├── frontend/      # Frontend React (Vite, Tailwind, shadcn/ui)
│   ├── README.md      # Documentação detalhada da aplicação
│   ├── docker-compose.yml
│   ├── start-dev.sh
│   └── start-dev.bat
├── package.json       # Configuração raiz (opcional / scripts gerais)
└── package-lock.json
```

---

## Pré‑requisitos

- **Node.js** 20+  
- **npm** 9+  
- **PostgreSQL** 15+  
- (Opcional) **Docker** e **Docker Compose** para subir tudo containerizado

---

## Como Rodar em Desenvolvimento

Do diretório raiz deste repositório:

```bash
cd lanchonete-saas
```

### Backend

```bash
cd backend
cp .env.example .env    # configure as variáveis, se ainda não fez
npm install
npm run dev
```

O backend sobe, por padrão, em `http://localhost:3333`.

### Frontend

Em outro terminal:

```bash
cd lanchonete-saas/frontend
npm install
npm run dev
```

O frontend sobe em `http://localhost:5173`.

---

## Scripts Úteis

Dentro de `lanchonete-saas/backend`:

- `npm run dev` – sobe API em modo desenvolvimento.
- `npm run db:push` – sincroniza schema Prisma com o banco.

Dentro de `lanchonete-saas/frontend`:

- `npm run dev` – sobe o app React em modo desenvolvimento.
- `npm run build` – build para produção.

---

## Como Versionar e Enviar para o GitHub

Exemplo de fluxo básico:

```bash
git init                     # apenas na primeira vez
git add .
git commit -m "chore: primeira versão do LancheExpress"

git remote add origin https://github.com/SEU_USUARIO/SEU_REPO.git
git push -u origin main
```

Depois disso, para atualizar:

```bash
git add .
git commit -m "chore: ajustes no layout do cardápio"
git push
```

---

## Documentação Detalhada

Toda a documentação funcional e técnica (módulos, serviços, rotas, telas, etc.) está centralizada em:

- [`lanchonete-saas/README.md`](./lanchonete-saas/README.md)

Use este README raiz como referência rápida de estrutura e fluxo de trabalho do repositório.

