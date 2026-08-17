# LP Manutenção de Portões

Landing page estática (HTML + CSS puro) para serviços de manutenção, reparo e automação de portões.

## Estrutura

```
index.html    # página principal
style.css     # fontes (Google Fonts "Sora") importadas como stylesheet local
```

## Deploy no GitHub

```bash
git init
git add .
git commit -m "Landing page - manutenção de portões"
git branch -M main
git remote add origin <URL_DO_SEU_REPOSITORIO>
git push -u origin main
```

## Deploy na Vercel

Não é necessário nenhum passo de build — é um site estático.

1. Acesse [vercel.com/new](https://vercel.com/new) e importe o repositório do GitHub.
2. Em "Framework Preset", selecione **Other**.
3. Deixe os campos de "Build Command" e "Output Directory" em branco (a Vercel serve `index.html` diretamente).
4. Clique em "Deploy".

Alternativamente, pelo terminal:

```bash
npm i -g vercel
vercel
```

## O que foi corrigido nos arquivos originais

- O `index.html` referenciava o CSS pelo caminho `./2.0_files/css2`, que não existia mais. Foi renomeado para `style.css` e o link foi corrigido.
- Os links do menu (Início, Serviços, Problemas, Como Funciona, FAQ, Contato) apontavam para uma URL temporária e assinada (que expira) em vez de apontar só para a âncora da própria página (ex: `#contato`). Isso foi corrigido para navegação interna funcionar normalmente.
- Foi removido um comentário técnico deixado pelo navegador ao salvar a página (`saved from url=...`).
