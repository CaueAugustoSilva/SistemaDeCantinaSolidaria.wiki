# Padrões de UI/UX e Identidade Visual IFRJ

Diretrizes visuais e de interação aplicadas em todas as telas do front-end (`src/frontend/src/`), garantindo coerência institucional, responsividade *mobile-first* (`RNF01`) e acessibilidade (`RNF08`).

---

## 1. Paleta Oficial IFRJ (Tokens Tailwind CSS v4)

Definida em `src/frontend/src/index.css` dentro do bloco `@theme`:

| Token CSS | Hexadecimal | Uso na Interface |
| :--- | :--- | :--- |
| `--color-ifrj-green` | `#1B6B38` | Botões primários, preços, ícones institucionais, indicadores de aba ativa e foco de teclado. |
| `--color-ifrj-green-dark` | `#14522B` | Estado *hover* de botões primários. |
| `--color-ifrj-green-deep` | `#0F3D20` | Cabeçalho superior da aplicação, títulos principais e banners de seção. |
| `--color-ifrj-green-soft` | `#E8F5EC` | Badges de status positivo (`Disponível`, `Entregue`), cards informativos e itens selecionados. |
| `--color-ifrj-red` | `#C8102E` | Alertas de validação, badge `Esgotado`, ações de exclusão/recusa e botão `Sair`. |
| `--color-ifrj-red-soft` | `#FDECEC` | Fundo suave de alertas de erro e sinalização de indisponibilidade. |
| `--color-ifrj-bg` | `#F4F6F5` | Fundo geral das páginas. |
| `--color-ifrj-surface` | `#FFFFFF` | Fundo de cartões (`ifrj-card`), modais e campos de formulário (`ifrj-input`). |
| `--color-ifrj-ink` | `#1A1D1B` | Texto principal (razão de contraste > 12:1 sobre branco). |
| `--color-ifrj-muted` | `#4A5550` | Rótulos secundários e descrições (razão de contraste > 7:1). |
| `--color-ifrj-border` | `#D5DDD8` | Bordas de cartões, inputs e divisores sutis. |

---

## 2. Classes Utilitárias Padronizadas (`@layer components`)

Para evitar repetição de classes e estilos inline nos componentes React, utilize as classes base definidas em `index.css`:

* `.ifrj-card` — Contêiner branco com bordas arredondadas (`rounded-2xl`) e borda institucional (`#D5DDD8`).
* `.ifrj-input` e `.ifrj-label` — Campos de formulário padronizados com anel de foco verde (`#1B6B38`) e espaçamento acessível.
* `.ifrj-btn-primary`, `.ifrj-btn-secondary` e `.ifrj-btn-danger` — Botões com estados de *hover*, *disabled* e feedback visual consistentes.

---

## 3. Responsividade Mobile-First e Acessibilidade (`RNF01` e `RNF08`)

* **Layout adaptável a partir de `360px`:** Coluna centralizada (`max-w-3xl mx-auto`) sem rolagem horizontal em smartphones e com boa legibilidade em desktop.
* **Navegação para Papel Duplo (`RN12`):** Usuários com `papel === 'ambos'` recebem uma barra de navegação inferior fixa no mobile para alternar entre **Vitrine do Campus** e **Painel Vendedor**.
* **Acessibilidade (WCAG 2.1 AA):**
  * Contraste mínimo de `4,5:1` em todos os textos e badges.
  * Todos os inputs possuem `<label htmlFor="...">` explícito e alertas utilizam `role="alert"` ou `role="status"`.
  * Imagens possuem texto alternativo (`alt`) descritivo; itens esgotados combinam texto `"Esgotado"`, opacidade reduzida e filtro `grayscale` (não dependendo apenas de cor).