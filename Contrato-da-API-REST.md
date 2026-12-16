# Contrato da API REST (FastAPI)

* **URL Base Local:** `http://127.0.0.1:8000`
* **Documentação Interativa (Swagger UI):** `http://127.0.0.1:8000/docs`
* **Autenticação:** Rotas protegidas exigem o cabeçalho HTTP `Authorization: Bearer <access_token>`.

---

## M1 — Contas, Vínculos e Perfis

| Método | Endpoint | Permissão | Comportamento e Regras Aplicadas |
| :--- | :--- | :--- | :--- |
| `POST` | `/usuarios/cadastro` | Pública | Cria conta no Supabase Auth (`email_confirm=True`) e em `usuarios`. Aceita apenas `comprador`, `vendedor` ou `ambos` (`RF01`, `RN12`, `RNF09`). |
| `POST` | `/usuarios/login` | Pública | Autentica e-mail/senha, bloqueia contas suspensas (`ativo = false`) e retorna `access_token` e `refresh_token` (`RF01`, `RN12`). |
| `GET` | `/usuarios/me` | Autenticado | Retorna os dados cadastrais do usuário autenticado. |
| `POST` | `/vendedores/ativar` | Autenticado | Habilita o perfil comercial para um comprador existente (`papel` passa para `ambos`) e cria registro em `perfis_vendedor` (`RF14`). |
| `GET` | `/vendedores/perfil` | Vendedor | Retorna `apresentacao`, `turnos_habituais` e `chave_pix` do vendedor autenticado (`RF14`). |
| `PUT` | `/vendedores/perfil` | Vendedor | Atualiza os dados comerciais e a chave Pix opcional do vendedor (`RF14`). |

---

## M2 — Produtos, Ofertas e Vitrine Digital

| Método | Endpoint | Permissão | Comportamento e Regras Aplicadas |
| :--- | :--- | :--- | :--- |
| `POST` | `/produtos/upload-foto` | Vendedor | Valida tipo (`JPG`, `PNG`, `WEBP`) e tamanho (máx. 5 MB), envia ao bucket `produtos-fotos` e retorna `url_foto` (`RF02`). |
| `GET` | `/produtos` | Pública | Lista produtos ativos com carregamento em lote de `ofertas_data` (evita consultas *N+1*, `RNF03`). Aceita filtros `vendedor_id`, `categoria`, `data` e `apenas_disponiveis`. |
| `POST` | `/produtos` | Vendedor | Cadastra novo produto e opcionalmente vincula datas de oferta (`RF02`, `RF03`). |
| `PUT` | `/produtos/{id}` | Vendedor (dono) | Atualiza dados cadastrais do item sem alterar preços históricos de pedidos já realizados (`RF02`, `RN03`). |
| `PATCH` | `/produtos/{id}/disponibilidade` | Vendedor (dono) | Alterna o status `disponivel` (`Disponível` / `Esgotado`) na vitrine (`RF05`). |
| `POST` | `/produtos/{id}/datas` | Vendedor (dono) | Substitui/vincula datas, turnos e quantidades previstas em `ofertas_data` (`RF03`). |
| `DELETE` | `/produtos/{id}` | Vendedor (dono) | Realiza exclusão lógica (`ativo = false`), preservando histórico de pedidos e vendas (`RN06`). |
| `GET` | `/vitrine` | Pública | Retorna produtos ativos com oferta na data consultada (padrão: data atual), bloqueando datas passadas e sinalizando itens esgotados (`RF04`, `RF05`, `RN09`). |

---

## M3, M4 e M6 — Pedidos, Atendimento e Histórico

| Método | Endpoint | Permissão | Comportamento e Regras Aplicadas |
| :--- | :--- | :--- | :--- |
| `POST` | `/pedidos` | Comprador | Agrupa itens por vendedor gerando pedidos independentes (`RN01`), bloqueia autocompra (`RN12`), valida encomenda futura (`RN10`), registra `preco_unitario_registrado` (`RN03`) e define status inicial `Pendente` (`RF07`). |
| `GET` | `/pedidos/meus` | Comprador | Lista histórico de pedidos do comprador autenticado com itens, valores históricos, status atual e motivo de recusa/cancelamento (`RF11`). |
| `GET` | `/pedidos/recebidos` | Vendedor | Lista fila de pedidos destinados ao vendedor autenticado (`RF08`, `RNF05`). |
| `PATCH` | `/pedidos/{id}/status` | Vendedor (dono) | Executa transições válidas (`Pendente` $\rightarrow$ `Aceito`/`Recusado`; `Aceito` $\rightarrow$ `Em Preparo` $\rightarrow$ `Pronto para Retirada` $\rightarrow$ `Entregue`; ou `Cancelado` antes da entrega). Exige justificativa para `Recusado` e `Cancelado` (`RF08`, `RF09`, `RN08`). |

---

## M5, M7 e M8 — Pagamentos, Vendas, Relatórios e Administração

| Método | Endpoint | Permissão | Comportamento e Regras Aplicadas |
| :--- | :--- | :--- | :--- |
| `POST` | `/pedidos/{id}/pagamentos` | Vendedor (dono) | Registra pagamento declaratório manual (`valor_pago`, `meio_pagamento`, `status_pagamento`: `pendente`, `parcial` ou `total`) sem integração bancária (`RF10`, `RN07`). |
| `POST` | `/pedidos/{id}/consolidar-venda` | Vendedor (dono) | Cria registro único em `vendas` somente se o pedido estiver `Entregue` e possuir valor efetivamente recebido (`RF10`, `RN04`). |
| `GET` | `/vendedores/resumo` | Vendedor | Retorna contagem de pedidos por situação, total de vendas concluídas e receita realizada excluindo pedidos não concluídos (`RF12`, `RN05`). |
| `GET` | `/regras` | Pública | Lista regras de participação e orientações gerais publicadas pela administração (`RF13`). |
| `POST` / `PUT` | `/regras` / `/regras/{id}` | Admin | Publica ou atualiza regras e avisos da Cantina (`RF13`, `RN12`). |
| `GET` | `/admin/usuarios` | Admin | Lista contas cadastradas na plataforma (`RF15`). |
| `PATCH` | `/admin/usuarios/{id}/ativo` | Admin | Suspende ou reativa uma conta preservando seus registros históricos (`RF15`, `RN12`). |