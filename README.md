# Vivemed CRM — Frontend

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)

Interface web do **Vivemed CRM**, projeto de estudo e portfólio voltado à visualização de clientes, oportunidades e atividades de uma rotina comercial. Este repositório contém o frontend; a API está em **[crm-api](https://github.com/bimozim/crm-api)**.

> **Status:** projeto em desenvolvimento. Os módulos descritos abaixo foram identificados no código-fonte; não representam uma homologação completa da aplicação.

## Telas e funcionalidades

- **Dashboard:** indicadores de clientes ativos, negócios abertos, valor do funil, oportunidades ganhas e atividades pendentes.
- **Clientes:** listagem, pesquisa por nome, cadastro, edição e ativação/desativação.
- **Oportunidades:** funil comercial com seis estágios, cadastro, edição, movimentação por arrastar e soltar e informações dos negócios.
- **Atividades:** visualização e filtro por status, cadastro de ligações, reuniões, tarefas e acompanhamentos, conclusão, cancelamento e reabertura.
- **Integração com a API:** requisições HTTP para o backend, tratamento de erros e feedback de carregamento.

## Tecnologias

| Área | Ferramentas |
| --- | --- |
| Framework | Next.js 16 (App Router) |
| Interface | React 19 |
| Linguagem | TypeScript |
| Estilos | Tailwind CSS 4 |
| Ícones | Lucide React |
| Qualidade de código | ESLint |

## Como executar localmente

### Pré-requisitos

- Node.js compatível com a versão do Next.js utilizada;
- npm;
- API **[crm-api](https://github.com/bimozim/crm-api)** em execução, se quiser utilizar as funcionalidades integradas.

### 1. Clone o projeto

```bash
git clone https://github.com/bimozim/crm-web.git
cd crm-web
```

### 2. Configure a API

Crie o arquivo `.env.local` na raiz do frontend:

```dotenv
NEXT_PUBLIC_API_URL=http://localhost:8080/api/v1
```

Esse valor também é utilizado como padrão pelo código de integração quando a variável não estiver definida.

### 3. Instale as dependências

```bash
npm ci
```

### 4. Inicie o ambiente de desenvolvimento

```bash
npm run dev
```

Acesse **http://localhost:3000**.

### Comandos disponíveis

| Comando | Função |
| --- | --- |
| `npm run dev` | Iniciar servidor de desenvolvimento |
| `npm run build` | Gerar build de produção |
| `npm run start` | Iniciar o build de produção |
| `npm run lint` | Executar ESLint |

## Organização do código

```text
src/
├── app/
│   ├── page.tsx               # Dashboard
│   ├── customers/             # Gestão de clientes
│   ├── opportunities/         # Funil comercial
│   └── activities/            # Atividades comerciais
├── components/                # Componentes reutilizáveis
├── lib/api.ts                 # Cliente HTTP da API
└── types/                     # Tipagens TypeScript
```

## Backend

A aplicação consome a API REST do **[Vivemed CRM Backend](https://github.com/bimozim/crm-api)**, responsável pela persistência e pelas operações de clientes, oportunidades e atividades.

**Observação:** o frontend foi desenvolvido para integrar-se ao backend. A documentação não afirma que todos os fluxos foram testados ponta a ponta ou que exista publicação estável disponível.

---

Desenvolvido como projeto de aprendizado em interfaces web, React, Next.js e integração com APIs REST.
