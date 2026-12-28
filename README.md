# 1_curriculo — Currículo Web Estático

> Currículo online de página única em HTML + Bootstrap com CSS já compilado, para apresentação profissional a recrutadores e parceiros (ex-`0_resume`).

**Status:** `pausado` (página estática funcional, pipeline de front e deploy por revisar) · **Domínio/cliente:** apresentação profissional pessoal · **Herança:** mãe `Desenvolvimento` → `0_hub`

## O que é / Para que serve

Versão em página web única do currículo de Kaê, baseada no template **Start Bootstrap — Resume v7.0.6** (Bootstrap 5.3.3, Font Awesome 6.3.0, Google Fonts `Saira Extra Condensed` e `Muli`).

A página pronta para servir está em `public/index.html`, com folha de estilo já compilada em `public/css/styles.css` e imagens em `public/assets/img/`. O repositório remoto atual é `git@github.com:budkee/1_curriculo.git` (GitHub, público). Não há dependência de build para abrir/servir o que já está em `public/`.

## Features e status

- [x] Página de currículo responsiva renderizando com CSS pré-compilado (`public/css/styles.css`), Bootstrap 5.3.3 via CDN e imagens locais
- [x] Seções de conteúdo em inglês: About, Experiences, Skills, Awards & Certifications (com badges Credly embutidos via script oficial da Credly) e Future Goals
- [~] **Assets JS locais quebrados/ausentes**: `public/index.html` referencia `<script src="js/scripts.js">` na linha 483, mas **não existe `public/js/scripts.js`** (resulta em 404 no navegador). O arquivo fonte está em `src/js/scripts.js`, mas contém `import "./style.scss";` (import de bundler Webpack que não existe em `src/js/` e não roda direto no navegador sem build). Sem esse JS, o scrollspy/colapso customizados do menu não inicializam (o collapse do Bootstrap 5 via `data-bs-toggle` em CDN continua funcionando).
- [~] **Âncoras do menu sem seção correspondente**: o menu aponta para `#education` e `#interests`, mas não existem `id="education"` nem `id="interests"` no HTML; as seções existentes são `#about`, `#experience`, `#skills`, `#awards` e `#objective` (esta última sem link no menu).
- [ ] **Pipeline de compilação SCSS/JS**: `src/scss/` e `src/js/` existem, porém não há `package.json`, `webpack.config.*` nem `gulpfile.js` versionado (e `_template.scss` está vazio).
- [ ] **CI/CD real e deploy automatizado**: `.gitlab-ci.yml` é apenas o **template de exemplo do GitLab** (`echo`s simulando build/test/deploy, inerte no GitHub). `fim_de_expediente.sh` é script pessoal de commit/push com mensagem fixa e comentário apontando para o antigo `gitlab.com/budkee.me/resume`. Não há workflow de GitHub Pages configurado no repo.

## Stack

HTML5, CSS pré-compilado (`public/css/styles.css` + source map), Bootstrap 5.3.3 (CDN), Font Awesome 6.3.0 (CDN), Google Fonts, embed JS da Credly (CDN). Fontes SCSS (`src/scss/`) e JS (`src/js/`) sem bundler configurado.

## Como instalar e executar (Docker)

**Este projeto não usa Docker** — não há `Dockerfile` nem `compose.yml` no repositório. É um site 100% estático: basta servir a pasta `public/` por HTTP.

### Execução nativa local (servidor HTTP do Python 3)

Não precisa instalar pacotes nem compilar nada:

```sh
# a partir da raiz do repositório (1_curriculo/)
python3 -m http.server 8080 --directory public
```

Acesse **http://localhost:8080**.

Para parar: `Ctrl+C` no terminal onde o servidor está rodando (não há containers ou processos em background criados pelo comando).

### Alternativa rápida
Abrir `public/index.html` diretamente no navegador também renderiza o conteúdo e o CSS, mas servir via `http.server` evita restrições de caminho relativas de alguns recursos.

### Editando estilos ou scripts fonte
Enquanto não houver `package.json`/bundler configurado (ver pendências em **Features e status**), alterações de layout/cores devem ser feitas diretamente em `public/css/styles.css` (ou compilar `src/scss/styles.scss` externamente com `sass` para `public/css/styles.css` após ajustar imports). Para corrigir o JS do menu, mover o JS puro para `public/js/scripts.js` (sem o `import "./style.scss"`) resolve o 404 sem precisar de bundler.

## Estrutura do repo

```text
1_curriculo/
├── public/                    # pasta servida (site estático pronto)
│   ├── index.html             # página única do currículo (sections: about, experience, skills, awards, objective)
│   ├── css/
│   │   ├── styles.css         # CSS Bootstrap/template já compilado (referenciado pelo index.html)
│   │   └── styles.css.map
│   └── assets/img/            # fotos, logo e favicon
├── src/                       # fontes não compiladas/sem pipeline ativo
│   ├── js/scripts.js          # script fonte do Start Bootstrap (contém import "./style.scss")
│   └── scss/                  # styles.scss, _variables.scss, _custom.scss, _template.scss
├── .gitlab-ci.yml             # template padrão de exemplo do GitLab (não executa build real; inerte no GitHub)
├── fim_de_expediente.sh       # script pessoal local de git add/commit/push (mensagem fixa)
├── .gitignore                 # ignora .DS_Store e node_modules/
└── README.md
```

## Pendências sugeridas para reativação

1. Criar `public/js/scripts.js` limpo (sem `import "./style.scss"`) ou remover a tag `<script src="js/scripts.js">` caso o comportamento padrão do Bootstrap seja suficiente.
2. Alinhar menu e seções (criar seções `education`/`interests` ou ajustar `href` para `#objective` e demais IDs existentes) e adicionar `alt` descritivos nas fotos (`profile.jpg` hoje tem `alt="..."`).
3. Adicionar `package.json` com script `sass` caso se queira manter `src/scss/` como fonte de verdade do CSS, e remover/substituir o `.gitlab-ci.yml` de exemplo por GitHub Actions (ex.: deploy estático no GitHub Pages a partir de `public/`).
