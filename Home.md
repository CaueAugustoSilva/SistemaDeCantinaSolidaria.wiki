# Cantina Solidária IFRJ — Wiki Técnica

Manual técnico vivo da implementação do **Sistema Web/App da Cantina Solidária do IFRJ (Campus Niterói)**, desenvolvido pela **Equipe Cão** (Cauê Augusto Silva, Gabriel Pires e Marcelo Oliveira).

Esta Wiki complementa os artefatos principais do repositório sem duplicá-los:
* **Instalação, variáveis `.env` e execução local:** consulte o [README.md](https://github.com/CaueAugustoSilva/SistemaDeCantinaSolidaria/blob/main/README.md).
* **Contexto, requisitos (RF, RNF, RN), casos de uso e diagramas C4/ER:** consulte a [Documentação Técnica](https://github.com/CaueAugustoSilva/SistemaDeCantinaSolidaria/blob/main/docs/Documentacao_Tecnica_Cantina_Solidaria_IFRJ.md) e a [Especificação de Requisitos](https://github.com/CaueAugustoSilva/SistemaDeCantinaSolidaria/blob/main/docs/Especificacao_de_Requisitos.md).
* **Acompanhamento de tarefas:** acesse os [Quadros Kanban (GitHub Projects)](https://github.com/CaueAugustoSilva/SistemaDeCantinaSolidaria/projects).

---

## Páginas desta Wiki

* [[Contrato-da-API-REST]] — Rotas FastAPI, permissões JWT e regras de negócio aplicadas em cada endpoint.
* [[Padroes-de-UI-UX-e-Identidade-IFRJ]] — Paleta institucional, tokens Tailwind CSS v4 e critérios de acessibilidade.
* [[Decisoes-de-Implementacao]] — Escolhas técnicas de código, segurança de sessão e fluxo de versionamento.

---

## Resumo das Entregas do MVP 

| Sprint | Módulos | Entregas Consolidadas | Rastreabilidade | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Sprint 1** | **M1** | Cadastro institucional mínimo, login JWT, bloqueio de contas suspensas, papéis (`comprador`, `vendedor`, `ambos`, `admin`) e ativação dinâmica de perfil comercial. | `RF01`, `RF14`, `RN12`, `RNF04`, `RNF09` | Concluída |
| **Sprint 2** | **M2** | CRUD de produtos com upload opcional de foto (`produtos-fotos`), agendamento de datas/turnos e Vitrine Digital filtrável com bloqueio de esgotados. | `RF02`–`RF05`, `RN06`, `RN09`, `RN10`, `RNF03` | Concluída |
| **Sprint 3** | **M3, M4, M6** | Sacola e checkout com separação automática por vendedor, bloqueio de autocompra, fila de atendimento, ciclo de status com justificativa e histórico do comprador. | `RF06`–`RF09`, `RF11`, `RN01`–`RN03`, `RN08`, `RN11`, `RN12` | Concluída |
| **Sprint 4** | **M5, M7, M8** | Registro manual de pagamentos (pendente/parcial/total), consolidação de venda após entrega, resumo gerencial de receita, regras da Cantina e gestão de contas pelo Admin. | `RF10`, `RF12`, `RF13`, `RF15`, `RN04`, `RN05`, `RN07`, `RNF05` | Concluída |