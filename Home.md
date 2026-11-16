# Plano do Projeto - Cantina Solidária do IFRJ

## 1. Identificação do Projeto
- **Equipe:** Equipe Cão (Campus Niterói — 2026.2)
- **Objetivo geral do MVP:** Desenvolver um sistema Web/App responsivo, simples e intuitivo para apoiar a divulgação da oferta de alimentos, o registro de encomendas e o acompanhamento das vendas realizadas por integrantes da comunidade acadêmica na Cantina Solidária do IFRJ.
- **Solução Proposta:** Uma plataforma web *mobile-first* (React + API REST em Python + Supabase/PostgreSQL) estruturada no padrão MVC, que atue como vitrine digital por data e instrumento de organização comercial para retirada presencial no campus, permitindo consultas, registro de pedidos e gerenciamento de status (`Pendente`, `Aceito`, `Em Preparo`, `Pronto para Retirada`, `Entregue` ou `Cancelado`), sem intermediação financeira automatizada ou entregas externas.

## 2. Organização das Releases e Sprints (Alocação de Requisitos)

O planejamento cobre integralmente os módulos **M1 a M8** (prioridade P1) e todos os 15 Requisitos Funcionais (`RF01` a `RF15`)[cite: 9], distribuídos em 3 Releases e 4 Sprints:

| Release | Sprint | Duração | Funcionalidades e Requisitos Alocados (MVP P1) | Entrega Funcional Prevista |
| :--- | :--- | :--- | :--- | :--- |
| **Release 1** | Sprint R1 | 2 semanas | **Setup & Arquitetura (`RNF06`, `RNF10`):** Estruturação do projeto MVC (React, Python) e configuração do banco PostgreSQL/Storage no Supabase.<br>**M1 (Contas e Perfis — `RF01`, `RF14`, `RN12`, `RNF04`, `RNF09`):** Cadastro mínimo e login (comprador, vendedor ou ambos), autenticação JWT e manutenção do perfil de vendedor (turnos e chave Pix opcional)[cite: 9].<br>**M2 (Vitrine — `RF02`, `RF03`, `RF04`, `RF05`, `RN06`, `RN09`, `RN10`):** Cadastro, edição e pausa (*soft delete*) de produtos (preço, foto opcional, disponível/esgotado); oferta por data; exibição da vitrine pública com filtros. | Primeira versão funcional com autenticação, cadastro de ofertas por data e consulta à vitrine digital. |
| **Release 2** | Sprint 1R2 | 1 semana | **M3 (Pedidos — `RF06`, `RF07`, `RN01`, `RN02`, `RN03`, `RN09`, `RN10`, `RN11`):** Realização de pedidos de um único vendedor contendo vários itens, escolha de data de retirada, preservação histórica do preço unitário, cálculo do total estimado e registro com status inicial *Pendente*.<br>*Tratamento de defeitos e ajustes da Release 1.* | Fluxo completo de montagem e solicitação de encomendas pelo comprador. |
| **Release 2** | Sprint 2R2 | 1 semana | **M4 (Atendimento — `RF08`, `RF09`, `RN02`, `RN04`, `RN08`):** Listagem de pedidos recebidos para o vendedor; ações de aceitar/recusar (com motivo), marcar como *Em Preparo*, *Pronto para Retirada*, *Entregue* ou *Cancelado* (com justificativa).<br>*Tratamento de defeitos e dívidas técnicas da Sprint 1R2.* | Fluxo operacional completo de atendimento, preparo e entrega dos pedidos. |
| **Release 3** | Sprint 1R3 | 1 semana | **M5 (Pagamentos — `RF10`, `RN04`, `RN07`):** Registro manual de pagamento (valor, meio e situação: pendente, parcial ou total) e consolidação da venda vinculada ao pedido entregue.<br>**M6, M7 e M8 (`RF11`, `RF12`, `RF13`, `RF15`, `RN03`, `RN05`, `RN06`, `RN12`):** Consulta básica de histórico e status pelo comprador; resumo simples de pedidos, vendas concluídas e receita para o vendedor; seção de regras da Cantina e painel administrativo para gestão/suspensão de contas.<br>*Estabilização final e validação dos RNFs (`RNF01` a `RNF10`).* | MVP consolidado com fechamento financeiro manual, histórico, indicadores básicos e administração. |

### Requisitos Transversais (Definition of Done)
Todas as sprints devem atender aos Requisitos Não Funcionais da documentação técnica: layout *mobile-first* a partir de 360px (`RNF01`), compatibilidade entre navegadores (`RNF02`), tempo de resposta inferior a 2s (`RNF03`), segurança via JWT e isolamento de dados (`RNF04`, `RNF05`), acessibilidade WCAG 2.1 AA (`RNF08`) e conformidade com a LGPD (`RNF09`)[cite: 9].

## 3. Links Importantes
- [Repositório Oficial (Código-fonte e Issues)](https://github.com/CaueAugustoSilva/SistemaDeCantinaSolidaria)
- [Quadro Kanban (GitHub Projects)](https://github.com/users/CaueAugustoSilva/projects/1)
- [Documentação Técnica (Requisitos, Arquitetura C4, Diagrama de Classes e Modelo Lógico)](#)
- [Especificação dos Requisitos e Matriz de Rastreabilidade](#)

*(Nota: Após subir o arquivo `Documentacao_Tecnica_Cantina_Solidaria_IFRJ.md` no repositório, substitua os símbolos `#` acima pelo link direto do arquivo no GitHub).*

## 4. Equipe
- **Cauê Augusto** (`@CaueAugustoSilva`) - *Desenvolvedor Full-Stack / Scrum Master*
- **Marcelo Oliveira** - *Desenvolvedor Full-Stack*
- **Gabriel Pires** - *Desenvolvedor Full-Stack*