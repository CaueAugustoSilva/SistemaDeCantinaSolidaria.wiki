# Dívidas Técnicas — Sistema de Cantina Solidária

Esta página documenta, classifica e acompanha as dívidas técnicas identificadas no **Sistema de Cantina Solidária** (arquitetura **FastAPI + React/Tailwind CSS v4 + Supabase**), garantindo visibilidade sobre manutenibilidade, qualidade interna e rastreabilidade com o quadro Kanban do projeto.

---

## Critérios de Classificação

* **Tipo:**
  * **Arquitetura:** Decisões estruturais, integrações externas e fluxos sistêmicos.
  * **Código:** Acoplamento, duplicação, legibilidade e organização de camadas.
  * **Testes:** Cobertura de testes unitários, de integração e ponta a ponta (E2E).
  * **Banco de Dados:** Versionamento de schemas, índices, performance de queries e políticas RLS.
  * **Modelagem:** Estruturação de entidades, relacionamentos e rastreabilidade de domínio.
* **Intencionalidade:**
  * **Intencional:** Débito assumido conscientemente para viabilizar a entrega do MVP dentro do prazo.
  * **Não Intencional:** Débito emergente decorrente da evolução incremental do código ou refatorações parciais.

---

## Registro de Dívidas Técnicas

| ID | Descrição | Tipo | Intencionalidade | Situação | Card Kanban / Issue |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **DT-01** | Fluxo de pagamento dependente de confirmação manual pelo vendedor, sem arquitetura assíncrona ou webhook para conciliação automática (Pix/gateway). | Arquitetura | Intencional | Concluída | [Conciliação de Pagamentos](https://github.com/CaueAugustoSilva/SistemaDeCantinaSolidaria/issues/47) |
| **DT-02** | Acoplamento direto entre rotas/controllers FastAPI, regras de autorização por papel e chamadas ao cliente Supabase, sem camada dedicada de repositórios/serviços. | Código | Não Intencional | Aberta | [Camada de Serviços e Repositórios](https://github.com/CaueAugustoSilva/SistemaDeCantinaSolidaria/issues/48) |
| **DT-03** | Ausência de scripts de migration versionados e políticas de *Row Level Security* (RLS) declarativas no repositório Git após o setup inicial no Supabase. | Banco de Dados | Intencional | Aberta | [Versionamento de Migrations e RLS](https://github.com/CaueAugustoSilva/SistemaDeCantinaSolidaria/issues/49) |
| **DT-04** | Falta de entidade relacional dedicada (`pedido_status_historico`) para auditar transições de estado, timestamps, responsável e motivo de cancelamento dos pedidos. | Modelagem | Não Intencional | Concluída | [Modelagem de Histórico de Pedidos](https://github.com/CaueAugustoSilva/SistemaDeCantinaSolidaria/issues/50) |
| **DT-05** | Gerenciamento de estado servidor e cache de requisições no frontend React via `useEffect`/`useState`, ocasionando chamadas redundantes entre rotas da vitrine e painéis. | Código | Não Intencional | Concluída | [Cache e Estado Assíncrono no Frontend](https://github.com/CaueAugustoSilva/SistemaDeCantinaSolidaria/issues/51) |
| **DT-06** | Ausência de pipeline de compressão, redimensionamento e validação estrita de mídia no upload de fotos de produtos para a vitrine digital. | Arquitetura | Intencional | Aberta | [Pipeline de Otimização de Imagens](https://github.com/CaueAugustoSilva/SistemaDeCantinaSolidaria/issues/52) |
| **DT-07** | Duplicação residual de classes utilitárias Tailwind CSS v4 em formulários de autenticação e perfil do vendedor após o redesign institucional IFRJ. | Código | Não Intencional | Concluída | [Componentização UI IFRJ](https://github.com/CaueAugustoSilva/SistemaDeCantinaSolidaria/issues/53) |

---

## Estratégia de Priorização e Pagamento

1. **Curto Prazo (Estabilidade e Qualidade Interna):** Quitar **DT-01** (testes dos fluxos críticos), **DT-04** (migrations e RLS versionados) e finalizar **DT-08** (componentização UI IFRJ).
2. **Médio Prazo (Manutenibilidade e Auditoria):** Refatorar **DT-03** (camada de serviços/repositórios), implementar **DT-05** (histórico de status de pedidos) e adotar **DT-06** (gerenciamento de cache no frontend).
3. **Longo Prazo (Escalabilidade):** Evoluir **DT-07** (otimização de imagens na vitrine) e **DT-02** (integração de pagamentos assíncronos).