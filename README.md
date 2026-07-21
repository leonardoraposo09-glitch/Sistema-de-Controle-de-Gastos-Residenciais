# Sistema de Controle de Gastos Residenciais

Sistema completo para gerenciar finanças residenciais com cadastro de pessoas e transações.

## 🎯 Objetivos

- ✅ Cadastro de pessoas (criação, deleção, listagem)
- ✅ Cadastro de transações (receitas e despesas)
- ✅ Consulta de totais por pessoa e da família
- ✅ Validação de menores de idade (apenas despesas)
- ✅ Persistência de dados em banco de dados

## 🛠️ Tecnologias

### Backend
- .NET 8 / C#
- ASP.NET Core Web API
- Entity Framework Core
- SQLite (banco de dados)

### Frontend
- React 18
- TypeScript
- Axios (requisições HTTP)
- Tailwind CSS (estilização)

## 📁 Estrutura do Projeto

```
/
├── backend/               # Projeto ASP.NET Core
│   ├── Models/           # Modelos de dados (Person, Transaction)
│   ├── Controllers/       # Controllers da API
│   ├── Data/             # Contexto do banco de dados
│   ├── DTOs/             # Data Transfer Objects
│   ├── Services/         # Lógica de negócio
│   └── Program.cs        # Configuração principal
│
└── frontend/             # Projeto React + TypeScript
    ├── src/
    │   ├── components/   # Componentes React
    │   ├── pages/        # Páginas
    │   ├── services/     # Chamadas à API
    │   ├── types/        # Tipos TypeScript
    │   └── App.tsx       # Componente principal
    └── package.json
```

## 🚀 Como Executar

### Backend
```bash
cd backend
dotnet restore
dotnet ef database update
dotnet run
```

Backend rodará em: `https://localhost:5001`

### Frontend
```bash
cd frontend
npm install
npm start
```

Frontend rodará em: `http://localhost:3000`

## 📝 Documentação

Todos os arquivos contêm comentários explicativos sobre a lógica implementada.

## 👥 Requisitos

- .NET 8 SDK
- Node.js 18+
- npm ou yarn