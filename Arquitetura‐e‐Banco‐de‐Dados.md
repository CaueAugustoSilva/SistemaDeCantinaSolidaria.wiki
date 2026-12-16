SistemaDeCantinaSolidaria/
├── database/
│   └── 01_sprint_r1_schema.sql      # Schema PostgreSQL (M1 e M2)
├── docs/                            # Documentação técnica e especificação
└── src/
    ├── backend/
    │   └── app/
    │       ├── controllers/         # Rotas HTTP (usuario, vendedor, produto, vitrine)
    │       ├── models/              # Schemas Pydantic de entrada e saída
    │       ├── services/            # Regras transversais e autenticação (auth_service.py)
    │       ├── database.py          # Cliente Supabase
    │       └── main.py              # Configuração FastAPI e CORS
    └── frontend/
        └── src/
            ├── pages/               # Views React (Auth, Vitrine, ProdutosVendedor, PerfilVendedor, AreaComprador)
            ├── services/            # Cliente HTTP fetch com token JWT (api.js)
            ├── App.jsx              # Roteamento protegido por papel (react-router-dom)
            └── index.css            # Tokens oficiais IFRJ e utilitários Tailwind v4