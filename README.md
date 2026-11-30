# Leandro Lisardo — Site Pessoal

Site estático de marca pessoal. Sem dependências, sem build step. HTML + CSS + JS puro.

---

## Estrutura

```
leandro-lisardo/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── main.js
└── README.md
```

---

## Como publicar no GitHub Pages

### 1. Crie o repositório

Acesse [github.com/new](https://github.com/new) e crie um repositório com o nome:

```
leandro-lisardo
```

Deixe marcado como **Public**. Não inicialize com README.

---

### 2. Suba os arquivos via terminal

```bash
# Entre na pasta do projeto
cd leandro-lisardo

# Inicie o git
git init

# Adicione todos os arquivos
git add .

# Commit inicial
git commit -m "feat: site inicial"

# Aponte para o repositório remoto (substitua SEU_USUARIO pelo seu usuário do GitHub)
git remote add origin https://github.com/SEU_USUARIO/leandro-lisardo.git

# Suba para o branch main
git push -u origin main
```

---

### 3. Ative o GitHub Pages

1. Acesse o repositório no GitHub
2. Clique em **Settings** > **Pages** (menu lateral)
3. Em **Branch**, selecione `main` e pasta `/ (root)`
4. Clique em **Save**

Em até 2 minutos o site estará disponível em:

```
https://SEU_USUARIO.github.io/leandro-lisardo
```

---

## Personalização

| O que alterar | Onde |
|---|---|
| Nome e título | `index.html` → seção hero |
| Email de contato | `index.html` → seção contato |
| Links LinkedIn/Instagram | `index.html` → `.social-links` |
| Cores | `css/style.css` → variáveis no `:root` |
| Textos das frentes | `index.html` → `.frentes-grid` |

---

## Domínio personalizado (opcional)

Para apontar um domínio próprio (ex: `leandrolisardo.com`):

1. Crie um arquivo `CNAME` na raiz do repositório com o conteúdo:
   ```
   leandrolisardo.com
   ```
2. No seu provedor de domínio, adicione um registro DNS tipo `CNAME` apontando para:
   ```
   SEU_USUARIO.github.io
   ```
3. No GitHub Pages (Settings > Pages), informe o domínio customizado.
