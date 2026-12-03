# PixelForge: Guia de Setup Gamer

Guia interativo em português desenvolvido para auxiliar jogadores a compreenderem conceitos de hardware, desempenho gráfico e periféricos sem depender de jargões técnicos complexos[cite: 1].

---

## Funcionalidades

- **Glossário Interativo:** Busca em tempo real com normalização de acentos/maiúsculas, filtro por categorias (`Desempenho`, `Imagem`, `Hardware`, `Periféricos`) e contador dinâmico de resultados.
- **Carrossel de Setups:** Galeria com ilustrações vetoriais (`SVG`) geradas dinamicamente via JavaScript, com suporte a botões, indicadores visuais e navegação por teclado.
- **Painel de Acessibilidade:** Controles flutuantes para alternância entre **Modo Claro e Escuro** (com detecção automática da preferência do sistema), **Alto Contraste**, ajuste escalável de fonte (`90%` a `150%`) e **Pausa de Animações**.
- **Autenticação e Sessão Simulada:** Fluxo completo de cadastro, login e logout com persistência via `localStorage` e armazenamento seguro de senhas no cliente utilizando hash `SHA-256` com *salt* aleatório (`Web Crypto API`).
- **Formulário de Contato:** Validação de campos no navegador com mensagens de erro contextualizadas.

---

## Acessibilidade e Boas Práticas (WCAG)

O projeto foi estruturado seguindo diretrizes de acessibilidade web:
- **Semântica e Navegação:** Uso de *landmarks* HTML5 (`header`, `main`, `section`, `footer`), link de salto rápido (*"Pular para o conteúdo"*) e foco visível (`:focus-visible`).
- **Padrões WAI-ARIA:** Abas do glossário com suporte às teclas `ArrowLeft` e `ArrowRight`, regiões dinâmicas com `aria-live="polite"` e estados de botões com `aria-pressed` e `aria-expanded`.
- **Formulários Inclusivos:** Associação de dicas e mensagens de erro aos campos via `aria-describedby` e sinalização de estado com `aria-invalid`.
- **Conforto Visual:** Respeito nativo às *media queries* `prefers-color-scheme` e `prefers-reduced-motion`, além de suporte a `env(safe-area-inset-*)` para dispositivos móveis.

---

## Como Executar

O projeto não utiliza dependências externas ou etapas de *build* (HTML, CSS e JavaScript puros):

1. Clone ou baixe este repositório.
2. Abra o arquivo `index.html` diretamente em qualquer navegador moderno (ou utilize uma extensão como o *Live Server* no VS Code).

> **Nota:** Como se trata de um projeto de demonstração *front-end*, nenhum dado é enviado a servidores externos — cadastros e preferências ficam salvos exclusivamente no `localStorage` do navegador.

---

## Tecnologias Utilizadas

- **HTML5** (estrutura semântica e SVG inline)
- **CSS3** (Custom Properties, Grid, Flexbox, temas dinâmicos e responsividade)
- **JavaScript ES6+** (manipulação do DOM, `Web Crypto API` e `localStorage`)
- **Tipografia:** Google Fonts (*Chakra Petch* e *Figtree*)

---

## Histórico de Versões (Evolução do Projeto)

- **v1.0 (`etapa-1-wireframe.html`):** Esqueleto estrutural (*wireframe* de baixa fidelidade) definindo o grid principal, cabeçalho fixo e hierarquia semântica[cite: 1].
- **v2.0 (`etapa-2-modulos.html`):** Implementação dos módulos funcionais em JavaScript (glossário com filtro por abas WAI-ARIA, busca dinâmica, carrossel e formulário)[cite: 1].
- **v3.0 (`etapa-3-identidade-visual.html`):** Aplicação da paleta de cores baseada em psicologia das cores e validação de contraste WCAG AAA, tipografia Chakra Petch / Figtree e ilustrações SVG[cite: 1].
- **v4.0 (`index.html`):** Versão final completa contendo Modo Escuro, Painel de Acessibilidade (alto contraste, ajuste de fonte, pausa de animações), tela de login simulada e persistência via `localStorage`[cite: 1].

---

## Autor

- **Felipe Menezes da Costa Marinello** – RA 22602246[cite: 1]
- **Disciplina:** Desenvolvimento de Interfaces (2/2026)[cite: 1]
