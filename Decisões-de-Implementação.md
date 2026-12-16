# Decisões Técnicas de Implementação

Registro das soluções práticas adotadas durante o desenvolvimento do código para resolver gargalos técnicos, garantir segurança e manter o projeto alinhado ao escopo do MVP.

---

## 1. Front-end Desacoplado do SDK do Supabase

* **Decisão:** O front-end React **não** importa o SDK do Supabase nem armazena chaves de API do banco; toda comunicação ocorre exclusivamente via API REST FastAPI (`src/frontend/src/services/api.js`).
* **Motivo:** Centraliza as regras de negócio (`RN01`–`RN12`) no back-end, impede exposição acidental de chaves privilegiadas no navegador e mantém a separação limpa da arquitetura MVC.

---

## 2. Isolamento de Clientes Supabase no Back-end (`database.py`)

* **Decisão:** Separar o cliente administrativo (`SUPABASE_SERVICE_ROLE_KEY`, usado para consultas gerenciais, upload no Storage e provisionamento via `admin.create_user`) de clientes temporários criados com `SUPABASE_ANON_KEY` para operações de login (`sign_in_with_password`) e validação de token (`get_user`).
* **Motivo:** Evita que o estado de sessão de um usuário sobrescreva o cabeçalho `Authorization` global do cliente compartilhado no servidor FastAPI durante requisições simultâneas, além de contornar o limite de envio de e-mails (`Email rate limit exceeded`) no cadastro de testes.

---

## 3. Sessão Isolada por Aba com `sessionStorage`

* **Decisão:** Armazenar o token JWT da sessão no `sessionStorage` do navegador (em vez de `localStorage`).
* **Motivo:** Permite abrir duas abas novas no mesmo navegador e testar simultaneamente o fluxo completo entre um **Comprador** (aba 1) e um **Vendedor** (aba 2) sem conflito de tokens entre as abas.

---

## 4. Carregamento em Lote na Vitrine e Catálogo (`RNF03`)

* **Decisão:** Em `GET /produtos` e `GET /vitrine`, buscar todas as ofertas de `ofertas_data` e perfis de `perfis_vendedor` / `usuarios` em consultas em lote (`in_(...)`) e agrupar em memória por dicionário, em vez de consultar o banco dentro de loops.
* **Motivo:** Elimina o problema de *N+1 queries* via HTTP/PostgREST e mantém o tempo de resposta da vitrine bem abaixo do limite de 2 segundos estabelecido no `RNF03`.

---

## 5. Camada de Serviços (`Service Layer`) para Regras Críticas

* **Decisão:** Concentrar validações transversais e máquinas de estado em `src/backend/app/services/` (como `auth_service.py` e serviços de pedidos/vendas), mantendo os arquivos em `controllers/` focados no tratamento HTTP.
* **Motivo:** Facilita a manutenção e garante que regras como o bloqueio de autocompra (`RN12`), transições válidas de pedido (`RN08`) e consolidação única de venda (`RN04`) sejam aplicadas de forma uniforme.