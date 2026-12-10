# Changelog

Formato baseado no [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/). Versionamento semântico.

## [1.2.0] — Em preparação

Correções de bugs e melhorias de robustez.

### Corrigido

- Validação do formato dos seletores em `UIEngine._resolve()` (`#id` ou `.classe`) antes da consulta ao DOM.
- Inclusão de borda transparente explícita em `.btn` para preservar a apresentação visual em modos de alto contraste (*Forced Colors*).
- Revisão das declarações `!important` em `@layer utilities` para evitar conflitos com as camadas de tema.

## [1.1.1] — Correções de consistência, acessibilidade e documentação

Versão de manutenção incremental. Nenhuma classe foi renomeada e nenhum atributo `data-*` teve seu significado alterado. Novas funcionalidades, como o carrossel, foram reservadas para versões posteriores.

### Corrigido

- Tema salvo não era aplicado após recarregar a página. O atributo `data-theme="light"` fixo no `<html>` impedia a leitura do `localStorage`. O método `initTheme()` passou a respeitar a precedência: escolha salva, atributo `data-theme` do HTML e, por último, tema `light`. Os valores permitidos também passaram a ser validados.
- Header transparente mantinha links invisíveis mesmo durante a navegação por teclado. A implementação de `:focus-within` garante a visibilidade dos elementos focáveis, atendendo ao critério WCAG 2.4.7.
- Âncoras ficavam ocultas sob o header sticky. Foram adicionados o token `--header-h` e a propriedade `scroll-padding-top` ao elemento `html`.
- Menu mobile não fechava ao selecionar links internos. O fechamento passou a ocorrer automaticamente, sem devolver o foco ao gatilho quando a navegação envolve uma âncora.
- Página atual em `docs.html` não recebia o destaque visual esperado. O uso de `.is-active` foi substituído por `aria-current="page"`.
- Uso inadequado de `aria-expanded` em elementos `<a>` e `<div>`. O atributo passou a ser aplicado somente a botões e elementos com `role="button"`.
- Abas não possuíam associação adequada com seus respectivos painéis. O engine passou a gerar `aria-controls` e `aria-labelledby`, incluindo a criação automática de `id` quando necessário.
- Diálogos sem nome acessível. Elementos `[role="dialog"]` sem `aria-label` ou `aria-labelledby` passaram a referenciar o primeiro título interno.
- Ausência de estilo específico para `nav-dropdown-trigger`. Foi criada uma regra dedicada para `button.nav-link` e `.nav-dropdown-trigger`.
- Conflito entre `.brand-logo` utilizado para imagens em `ui.css` e textos no tema. A identificação textual da marca foi padronizada com `.header-brand` e `.brand-title`, mantendo `.brand-logo` para imagens e preservando o estado `is-transparent`.
- Regra `.section-alt` duplicada. A declaração foi centralizada em `core.css`.
- Classes genéricas vinculadas indevidamente ao tema. `.lead-text`, `.action-group` e `.btn-sm` foram transferidas para `ui.css`.
- Camada `theme` não estava sendo utilizada corretamente. A folha de estilos foi ajustada para `@layer theme`, posicionada como última camada da cascata.
- Documentação e exemplos em `docs.html` e `README.md` foram revisados, com remoção de resíduos textuais, correção de links, codificação UTF-8, formatação dos blocos de código e atualização da estrutura de diretórios e camadas.
- Caminho do módulo JavaScript foi padronizado para o ponto de entrada de módulos ES6 do projeto.

### Alterado

- Versão `1.1.1` unificada entre o motor (`VERSION`), páginas de demonstração e documentação.
- Rolagem de âncoras passou a utilizar os recursos nativos `scroll-behavior` e `scroll-padding-top` do CSS, substituindo `handleSmoothScroll`. A atualização de `aria-current` passou a utilizar o evento `hashchange`.
- Inicialização do `UIEngine` tornou-se idempotente, evitando execuções duplicadas durante o carregamento do módulo.
- Propriedades `padding` e `font-variant` dos títulos `h1` a `h6` passaram a ser configuráveis pelos tokens `--heading-padding` e `--heading-variant`, preservando o padrão visual existente.
- Marcação HTML das demonstrações foi aprimorada com skip link, `aria-label` em elementos `<nav>`, listas semânticas, `aria-hidden` em ícones decorativos, `rel="noopener noreferrer"` em links externos e atributos `name`, `autocomplete` e `required` nos formulários.

### Adicionado

- Classe `.skip-link` e regras `:where(pre)` e `:where(code)` em `ui.css`.
- Tokens `--header-h`, `--heading-padding` e `--heading-variant` em `core.css`.
- Atributo `data-no-submit` em `<form>`, substituindo o uso de `onsubmit` inline e permitindo compatibilidade com políticas CSP.
- Preenchimento automático inicial dos atributos `aria-controls` e `aria-expanded` em elementos `button[data-toggle]`.

### Não alterado

- Utilitários existentes em `core.js`: `rafThrottle`, `getFocusable` e `trapFocus`.
- Arquivo `LICENSE`.
- Implementação `handleCarousel` no motor. O recurso permanece sem o CSS definitivo das classes `.c-carousel__*`, previsto para a versão `1.3.0`.

### Pendências conhecidas

- Implementação completa do CSS e dos recursos de acessibilidade do carrossel, prevista para a versão `1.3.0`.
- Revisão do nome do diretório `js/core-js/` antes de eventual publicação em registro de pacotes, para evitar colisões de nomenclatura.
- Implementação do suporte à preferência automática de tema por `prefers-color-scheme` quando não houver escolha salva.
- Avaliação da geração de um bundle único em `dist/` e da estrutura de `package.json` para distribuição.
- Ampliação da cobertura de testes automatizados, contemplando marcação HTML, acessibilidade por teclado e comportamento do `UIEngine`.
