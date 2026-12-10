# CAFFE — CSS Automation For Front End

Biblioteca front-end nativa (**HTML5 + CSS3 + JavaScript ES6+**), sem *build step* e sem dependências externas, construída sobre três pilares: **CSS Cascade Layers** para controle determinístico de especificidade, **Design Tokens** via Custom Properties e um **motor de automação de UI** baseado inteiramente em delegação de eventos.

O objetivo do CAFFE não é competir com *frameworks* utilitários (Tailwind) ou bibliotecas de componentes pesadas (Bootstrap), mas entregar uma base arquitetural mínima, auditável e segura para projetos que exigem HTML/CSS/JS puro com cascata previsível, acessibilidade nativa e zero *binding* manual de eventos.

**Versão atual:** `1.1.1` (veja o [CHANGELOG](CHANGELOG.md) e a [Licença MIT](LICENSE)).

---

## Sumário

- [Início rápido](#início-rápido)
- [Estrutura de diretórios](#estrutura-de-diretórios)
- [Arquitetura](#arquitetura)
  - [1. Camadas CSS (`@layer`)](#1-camadas-css-layer)
  - [2. Design Tokens e Breakpoints](#2-design-tokens-e-breakpoints)
  - [3. Motor de automação (`UIEngine`)](#3-motor-de-automação-uiengine)
- [Referência de Layout, Componentes e Utilitários](#referência-de-layout-componentes-e-utilitários)
- [Temas (Light / Dark)](#temas-light--dark)
- [Acessibilidade (WCAG)](#acessibilidade-wcag)
- [Segurança e CSP](#segurança-e-csp)
- [Compatibilidade](#compatibilidade)
- [Roadmap](#roadmap)
- [Licença](#licença)

---

## Início rápido

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Projeto com CAFFE</title>
  <link rel="stylesheet" href="css/index.css">
</head>
<body>
  <a class="skip-link" href="#conteudo">Pular para o conteúdo</a>

  <header class="main-header">
    <div class="section-container nav-wrapper">
      <a href="#inicio" class="header-brand">
        <span class="brand-title">CAFFE</span>
      </a>
      <button type="button" data-theme-toggle class="btn btn-outline btn-sm">Tema</button>
    </div>
  </header>

  <main id="conteudo" class="section-main">
    <div class="section-container u-stack">
      <h1>Olá, CAFFE</h1>
      <button type="button" class="btn btn-primary" data-toggle="#modal-exemplo">Abrir Modal</button>
    </div>
  </main>

  <div id="modal-exemplo" class="modal">
    <div class="modal__content u-stack" role="dialog" aria-modal="true">
      <h2>Modal Nativo</h2>
      <p>Focus trap automático, fechamento por Esc ou backdrop e restauração de foco.</p>
      <button type="button" class="btn btn-outline" data-toggle="#modal-exemplo">Fechar</button>
    </div>
  </div>

  <script src="js/core-js/index.js" type="module"></script>
</body>
</html>
