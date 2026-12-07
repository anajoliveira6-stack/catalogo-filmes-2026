# 🎬 Catálogo de Filmes 2026

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento-yellow?style=for-the-badge)

## 👨‍💻 Sobre o Projeto

Este projeto foi desenvolvido como parte da minha jornada prática de aprendizado em desenvolvimento web front-end no curso de **Desenvolvimento de Sistemas**.

Meu objetivo aqui foi ir além de uma página estática simples: busquei construir uma interface bem estruturada e organizada para apresentar informações cinematográficas e elementos visuais de forma limpa, responsiva e acessível, aplicando padrões de organização de código utilizados no mercado.

---

## 📋 O que o Projeto Faz

A aplicação apresenta uma curadoria de títulos cinematográficos (*Fazendo Meu Filme*, *A Imperatriz Se Casou Novamente*, *O Rei Leão* e *Vestida para Casar*), reunindo em um só lugar:

- **Cartazes ilustrativos** otimizados em formato `.webp` e **sinopses completas**.
- **Ficha técnica e elenco** organizados de forma clara e estruturada.
- **Informações de exibição**, como datas de lançamento e detalhes gerais das produções.
- **Documentação de apoio** separada para organização dos textos e requisitos do projeto.

---

## 🛠️ Tecnologias e Tomada de Decisão

- **HTML5**
- **CSS3** (com separação entre `reset.css` e `main.css`)

### Por que optei por HTML5 e CSS3 puros?
Decidi construir este projeto **sem depender de frameworks ou bibliotecas externas**. Dominar os fundamentos nativos da web é essencial antes de abstrair código com ferramentas avançadas. Essa escolha técnica garante:
1. **Domínio total da base:** Compreensão real de como o navegador renderiza layouts, imagens e estilos.
2. **Arquitetura CSS limpa:** Uso de `reset.css` para padronizar estilos entre navegadores e `main.css` para estilização principal, além de imagens em `.webp` para carregamento mais rápido.
3. **Código manutenível:** Separação clara entre estrutura (`index.html`), estilos (`src/css`), mídia (`src/img`) e documentação interna (`_DOC`).

---

## ♿ Boas Práticas: HTML Semântico e Acessibilidade

Durante o desenvolvimento, priorizei a qualidade estrutural do código pensando tanto em motores de busca (SEO) quanto na experiência de usuários que dependem de tecnologias assistivas:

- **HTML Semântico:** Uso consciente de tags estruturais com significado real para o navegador (como cabeçalhos, seções temáticas e listas), evitando o excesso de `<div>` genéricas.
- **Acessibilidade:** Preenchimento descritivo dos atributos `alt` nos cartazes e uso de `aria-label` para dar contexto claro a leitores de tela durante a navegação entre os filmes do catálogo.

---

## 📁 Estrutura de Pastas

```text
📦 catalogo-filmes-2026
 ┣ 📂 _DOC
 ┃ ┣ 📜 infromações dos filmes.txt
 ┃ ┣ 📜 proj_catalogo_filmes.txt
 ┃ ┗ 📜 swap.txt
 ┣ 📂 src
 ┃ ┣ 📂 css
 ┃ ┃ ┣ 📜 main.css
 ┃ ┃ ┗ 📜 reset.css
 ┃ ┗ 📂 img
 ┃   ┣ 📜 cartaz_fazendo_meu_filme.webp
 ┃   ┣ 📜 cartaz_imperatriz_se_casou_n...webp
 ┃   ┣ 📜 cartaz_rei_leao.webp
 ┃   ┗ 📜 crataz_vestida_pra_casar.webp
 ┣ 📜 index.html
 ┣ 📜 package.json
 ┗ 📜 README.md
```

---

## 🚀 Como Executar Localmente

1. **Clone o repositório:**
   ```bash
   git clone https://github.com
   ```

2. **Acesse a pasta do projeto:**
   ```bash
   cd catalogo-filmes-2026
   ```

3. **Abra no navegador:**
   * Dê um duplo clique no arquivo `index.html`, ou
   * Abra a pasta no **VS Code**, clique com o botão direito em `index.html` e selecione **"Open with Live Server"**.

---

## 📬 Contato

Estou em busca de oportunidades para aplicar e expandir meus conhecimentos em desenvolvimento web. Vamos conversar!


* **GitHub:** [@anajoliveira6-stack](https://github.com)
* **E-mail:** anajujuba.2009@gmail.com
