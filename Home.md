# Cantina Solidária IFRJ — Wiki Técnica (Campus Niterói)

Sistema Web/App responsivo (*mobile-first*) desenvolvido pela **Equipe Cão** (Marcelo Oliveira, Cauê Augusto e Gabriel Pires) para divulgação de oferta, encomendas para retirada presencial e gestão comercial da Cantina Solidária do **IFRJ – Campus Niterói**.

---

## Links Rápidos do Projeto

* [Documentação Técnica Completa](https://github.com/CaueAugustoSilva/SistemaDeCantinaSolidaria/blob/main/docs/Documentacao_Tecnica_Cantina_Solidaria_IFRJ.md)
* [Especificação de Requisitos (v1.1)](https://github.com/CaueAugustoSilva/SistemaDeCantinaSolidaria/blob/main/docs/Especificacao_de_Requisitos.md)
* [Quadros Kanban das Sprints (GitHub Projects)](https://github.com/CaueAugustoSilva/SistemaDeCantinaSolidaria/projects)
* [Scripts do Banco de Dados (`database/`)](https://github.com/CaueAugustoSilva/SistemaDeCantinaSolidaria/tree/main/database)

---

## Navegação da Wiki

* [[Arquitetura-e-Banco-de-Dados]]
* [[Guia-de-Execucao-Local]]
* [[Contrato-da-API-REST]]
* [[Padroes-de-UI-UX-e-Identidade-IFRJ]]

---

## Status de Desenvolvimento do MVP (100% Concluído)

| Sprint | Módulos | Entregas Realizadas | Requisitos Cobertos | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Sprint 1** | **M1** | Cadastro institucional mínimo, login JWT, perfis (Comprador, Vendedor, Ambos, Admin) e ativação dinâmica de perfil comercial | `RF01`, `RF14`, `RN12`, `RNF04`, `RNF09` | Concluída |
| **Sprint 2** | **M2** | CRUD de produtos com foto (`produtos-fotos`), agendamento por data/turno e Vitrine Digital filtrável com bloqueio de esgotados | `RF02`–`RF05`, `RN06`, `RN09`, `RN10`, `RNF03` | Concluída |
| **Sprint 3** | **M3, M4, M6** | Sacola e checkout com separação automática por vendedor, bloqueio de autocompra, fila de atendimento, ciclo de status completo e histórico do comprador | `RF06`–`RF09`, `RF11`, `RN01`–`RN03`, `RN08`, `RN11`, `RN12` | Concluída |
| **Sprint 4** | **M5, M7, M8** | Registro manual de pagamentos (pendente/parcial/total), consolidação de vendas após entrega, resumo gerencial do vendedor, gestão de contas e regras da Cantina pelo Admin | `RF10`, `RF12`, `RF13`, `RF15`, `RN04`, `RN05`, `RN07`, `RNF05` | Concluída |