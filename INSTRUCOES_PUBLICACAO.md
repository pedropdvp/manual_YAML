# Instruções de publicação — `manual\_YAML`

Guia passo-a-passo para criar o repositório `manual\_YAML` na conta `pedropdvp` e publicá-lo no GitHub Pages.

> \*\*Pré-requisitos:\*\* Git instalado no Windows, conta GitHub activa (`pedropdvp`), `git` configurado com o teu nome e email.
>
> ```bash
> git config --global user.name "Pedro Vieira Pinto"
> git config --global user.email "<o-teu-email>@<dominio>"
> ```

\---

## Passo 1 · Criar o repositório no GitHub

1. Abre o browser e vai a [**https://github.com/new**](https://github.com/new).
2. Preenche os campos:

   * **Repository name:** `manual\_YAML`
   * **Description:** `Manual YAML Profissional — Configuração moderna para Full Stack, AI e DevOps. PT-PT.`
   * **Visibility:** Public (necessário para GitHub Pages gratuito)
   * **Initialize this repository with:** deixa **tudo desligado** (não criar README, .gitignore nem LICENSE — já temos)
3. Clica em **Create repository**.

No fim da criação, o GitHub vai mostrar instruções a começar por *"…or push an existing repository from the command line"*. Não as sigas — usa as instruções abaixo, que estão adaptadas para esta pasta.

\---

## Passo 2 · Inicializar Git localmente

Abre **PowerShell** ou **Git Bash** na pasta onde está esta documentação e executa:

```bash
# Posiciona-te na pasta manual\_YAML
cd manual\_YAML

# Inicializa repositório
git init -b main

# Adiciona todos os ficheiros
git add .

# Primeiro commit
git commit -m "Manual YAML Profissional v1.0 — edição inicial"
```

> \*\*Nota Windows:\*\* se o terminal mostrar `LF vs CRLF` warnings, podes ignorar — é o Git a normalizar finais de linha. Não afeta o conteúdo.

\---

## Passo 3 · Ligar ao remoto e fazer push

```bash
# Liga ao repositório remoto
git remote add origin https://github.com/pedropdvp/manual\_YAML.git

# Faz upload
git push -u origin main
```

Se for a primeira vez a fazer push de Windows, o GitHub vai pedir autenticação. A forma recomendada hoje é via **Personal Access Token (PAT)** em vez de password:

1. Vai a [**https://github.com/settings/tokens**](https://github.com/settings/tokens) → *Generate new token (classic)*.
2. Marca apenas os scopes: `repo` e `workflow`.
3. Copia o token gerado e usa-o como password no prompt do terminal.

Em alternativa, instala o **GitHub CLI** (`winget install GitHub.cli`) e autentica com `gh auth login` uma vez por todas.

\---

## Passo 4 · Activar o GitHub Pages

1. No browser, vai a [**https://github.com/pedropdvp/manual\_YAML/settings/pages**](https://github.com/pedropdvp/manual_YAML/settings/pages).
2. Em **Source**, escolhe **Deploy from a branch**.
3. Em **Branch**, escolhe **main** e a pasta **/docs**.
4. Clica em **Save**.

O GitHub vai começar a publicar. Em **30 a 90 segundos**, o site fica disponível em:

[**https://pedropdvp.github.io/manual\_YAML/**](https://pedropdvp.github.io/manual_YAML/)

> Se preferires uma URL personalizada (ex. `manual-yaml.pedropvp.com`), configura um \*Custom domain\* na mesma página e adiciona o registo DNS apontando para `pedropdvp.github.io`.

\---

## Passo 5 · Verificar

Abre [**https://pedropdvp.github.io/manual\_YAML/**](https://pedropdvp.github.io/manual_YAML/) num browser moderno (Chrome, Edge, Safari, Firefox). Deves ver:

* Capa editorial com tipografia **Fraunces** em destaque e cores quentes (papel creme, bordeaux, dourado).
* Índice estruturado em cinco partes com hiperligações para cada capítulo.
* Blocos de código em fundo escuro com fita lateral dourada.
* Callouts em painel creme com etiqueta em maiúsculas.
* Barra de progresso fina no topo durante o scroll.
* Botão circular "↑" no canto inferior direito (aparece após scroll).

> Se a página aparecer "nua" (sem estilo), espera mais um minuto — o GitHub Pages está a regenerar o site.

\---

## Passo 6 · Actualizações futuras

Sempre que quiseres publicar uma alteração:

```bash
# Edita o ficheiro (docs/index.html, README.md, etc.)
# Depois:
git add .
git commit -m "<mensagem clara, ex: 'Corrige typo no capítulo 7'>"
git push
```

O GitHub Pages republica automaticamente em poucos segundos.

\---

## Estrutura final do repositório

```
manual\_YAML/
├── docs/                       ← Servido pelo GitHub Pages
│   ├── index.html             ← Manual em HTML (página única)
│   └── Manual\_YAML.docx       ← Versão Word descarregável
├── Manual\_YAML.docx           ← Cópia na raiz (link directo no README)
├── README.md                  ← Página principal do repo
├── LICENSE                    ← CC BY-NC-SA 4.0
├── .gitignore
└── INSTRUCOES\_PUBLICACAO.md   ← Este ficheiro
```

\---

## Problemas frequentes

### "Permission denied (publickey)" ao fazer push

Estás a tentar usar SSH sem chave configurada. Muda o remoto para HTTPS:

```bash
git remote set-url origin https://github.com/pedropdvp/manual\_YAML.git
```

E autentica com PAT (Passo 3).

### Site mostra 404 depois de activar o Pages

Confirma que:

1. A pasta correcta está seleccionada em *Settings → Pages*: deve ser **/docs**, não a raiz.
2. O ficheiro `docs/index.html` está presente no repositório (vê em [https://github.com/pedropdvp/manual\_YAML/tree/main/docs](https://github.com/pedropdvp/manual_YAML/tree/main/docs)).
3. Esperaste pelo menos 90 segundos após activar.

### Fontes não carregam

O `index.html` usa **Google Fonts** (Fraunces, Inter, JetBrains Mono). Se a página estiver atrás de uma firewall ou se o utilizador estiver offline, as fontes caem para os fallbacks definidos (Georgia, sistema, monoespaçada). Não há acção necessária.

### Imagem do `og:image` para partilha em redes sociais

Se quiseres uma imagem de pré-visualização ao partilhar o link no LinkedIn, Twitter ou WhatsApp, adiciona em `docs/`:

```
docs/og-image.png    # 1200x630px, capa do manual
```

E acrescenta no `<head>` do `index.html`:

```html
<meta property="og:image" content="https://pedropdvp.github.io/manual\_YAML/og-image.png" />
```

\---

*Pronto. Quando o `pedropdvp.github.io/manual\_YAML/` abrir e mostrar a capa, está feito.*

