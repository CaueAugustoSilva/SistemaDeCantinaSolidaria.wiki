# Contrato da API REST (FastAPI)

* **URL Base Local:** `http://127.0.0.1:8000`
* **Documentação Interativa (Swagger UI):** `http://127.0.0.1:8000/docs`
* **Autenticação:** Rotas protegidas exigem o cabeçalho HTTP `Authorization: Bearer <access_token>`.

---

## Contas, Vínculos e Perfis

| Método | Endpoint | Permissão | Comportamento e Regras Aplicadas |
| :--- | :--- | :--- | :--- |
| `POST` | `/usuarios/cadastro` | Pública | Cria conta no Supabase Auth (`email_confirm=True`) e em `usuarios`. Aceita apenas `comprador`, `vendedor` ou `ambos`. |
| `POST` | `/usuarios/login` | Pública | Autentica e-mail/senha, bloqueia contas suspensas (`ativo = false`) e retorna `access_token` e `refresh_token`. |
| `GET` | `/usuarios/me` | Autenticado | Retorna os dados cadastrais do usuário autenticado. |
| `POST` | `/vendedores/ativar` | Autenticado | Habilita o perfil comercial para um comprador existente (`papel` passa para `ambos`) e cria registro em `perfis_vendedor` (`RF14`). |
| `GET` | `/vendedores/perfil` | Vendedor | Retorna `apresentacao`, `turnos_habituais` e `chave_pix` do vendedor autenticado. |
| `PUT` | `/vendedores/perfil` | Vendedor | Atualiza os dados comerciais e a chave Pix opcional do vendedor. |

---

## Produtos, Ofertas e Vitrine Digital

| Método | Endpoint | Permissão | Comportamento e Regras Aplicadas |
| :--- | :--- | :--- | :--- |
| `POST` | `/produtos/upload-foto` | Vendedor | Valida tipo (`JPG`, `PNG`, `WEBP`) e tamanho (máx. 5 MB), envia ao bucket `produtos-fotos` e retorna `url_foto`. |
| `GET` | `/produtos` | Pública | Lista produtos ativos com carregamento em lote de `ofertas_data`. Aceita filtros `vendedor_id`, `categoria`, `data` e `apenas_disponiveis`. |
| `POST` | `/produtos` | Vendedor | Cadastra novo produto e opcionalmente vincula datas de oferta. |
| `PUT` | `/produtos/{id}` | Vendedor (dono) | Atualiza dados cadastrais do item sem alterar preços históricos de pedidos já realizados. |
| `PATCH` | `/produtos/{id}/disponibilidade` | Vendedor (dono) | Alterna o status `disponivel` (`Disponível` / `Esgotado`) na vitrine. |
| `POST` | `/produtos/{id}/datas` | Vendedor (dono) | Substitui/vincula datas, turnos e quantidades previstas em `ofertas_data`. |
| `DELETE` | `/produtos/{id}` | Vendedor (dono) | Realiza exclusão lógica (`ativo = false`), preservando histórico de pedidos e vendas. |
| `GET` | `/vitrine` | Pública | Retorna produtos ativos com oferta na data consultada (padrão: data atual), bloqueando datas passadas e sinalizando itens esgotados. |

---

## Pedidos, Atendimento e Histórico

| Método | Endpoint | Permissão | Comportamento e Regras Aplicadas |
| :--- | :--- | :--- | :--- |
| `POST` | `/pedidos` | Comprador | Agrupa itens por vendedor gerando pedidos independentes, bloqueia autocompra, valida encomenda futura, registra `preco_unitario_registrado` e define status inicial `Pendente`. |
| `GET` | `/pedidos/meus` | Comprador | Lista histórico de pedidos do comprador autenticado com itens, valores históricos, status atual e motivo de recusa/cancelamento. |
| `GET` | `/pedidos/recebidos` | Vendedor | Lista fila de pedidos destinados ao vendedor autenticado. |
| `PATCH` | `/pedidos/{id}/status` | Vendedor (dono) | Executa transições válidas (`Pendente` $\rightarrow$ `Aceito`/`Recusado`; `Aceito` $\rightarrow$ `Em Preparo` $\rightarrow$ `Pronto para Retirada` $\rightarrow$ `Entregue`; ou `Cancelado` antes da entrega). Exige justificativa para `Recusado` e `Cancelado`. |

---

## Pagamentos, Vendas, Relatórios e Administração

| Método | Endpoint | Permissão | Comportamento e Regras Aplicadas |
| :--- | :--- | :--- | :--- |
| `POST` | `/pedidos/{id}/pagamentos` | Vendedor (dono) | Registra pagamento declaratório manual (`valor_pago`, `meio_pagamento`, `status_pagamento`: `pendente`, `parcial` ou `total`) sem integração bancária. |
| `POST` | `/pedidos/{id}/consolidar-venda` | Vendedor (dono) | Cria registro único em `vendas` somente se o pedido estiver `Entregue` e possuir valor efetivamente recebido. |
| `GET` | `/vendedores/resumo` | Vendedor | Retorna contagem de pedidos por situação, total de vendas concluídas e receita realizada excluindo pedidos não concluídos. |
| `GET` | `/regras` | Pública | Lista regras de participação e orientações gerais publicadas pela administração. |
| `POST` / `PUT` | `/regras` / `/regras/{id}` | Admin | Publica ou atualiza regras e avisos da Cantina. |
| `GET` | `/admin/usuarios` | Admin | Lista contas cadastradas na plataforma. |
| `PATCH` | `/admin/usuarios/{id}/ativo` | Admin | Suspende ou reativa uma conta preservando seus registros históricos. |