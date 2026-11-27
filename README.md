# landing-pages-e-sites

Cada landing page ou site fica na sua própria pasta, e cada pasta vira um link diferente no GitHub Pages:

```
https://qavenai.github.io/landing-pages-e-sites/<nome-da-pasta>/
```

## Projetos

| Projeto | Pasta | Link |
| --- | --- | --- |
| Caio Bastos Tattoo | [`caio-bastos-tattoo/`](caio-bastos-tattoo/) | https://qavenai.github.io/landing-pages-e-sites/caio-bastos-tattoo/ |

## Como adicionar um projeto novo

1. Crie uma pasta com um nome curto, em minúsculas e com hífens (ex.: `studio-fulano`).
2. Coloque dentro dela um `index.html` e os arquivos que ele usa (imagens em `assets/`).
3. Use sempre caminhos relativos (`assets/foto.webp`, não `/assets/foto.webp`), para a página funcionar dentro da pasta.
4. Adicione uma linha na tabela acima.

## Publicação

O site é servido pelo GitHub Pages direto da branch `main`. Ativação (só uma vez): **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.

O arquivo `.nojekyll` na raiz faz o GitHub servir os arquivos como estão, sem processar com Jekyll.
