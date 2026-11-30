# Site — Relatório Dependência Digital 2026

Site estático de uma página com o PDF do relatório para download.

## Arquivos

- `index.html` — página única (HTML + CSS embutido, sem dependências)
- `capa.jpg` — capa do relatório usada na página
- `Relatorio_Dependencia_Digital_2026.pdf` — relatório para download (37 páginas, 8,4 MB)
- `.nojekyll` — diz ao GitHub Pages para não processar com Jekyll (evita problema com arquivos/acentos)

## Publicar no GitHub Pages

```bash
git init
git add .
git commit -m "Site do relatório Dependência Digital 2026"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/SEU-REPO.git
git push -u origin main
```

Depois: **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `/ (root)` → Save**.

Em ~1 minuto o site fica em `https://SEU-USUARIO.github.io/SEU-REPO/`.

## Testar localmente

```bash
python3 -m http.server 8000
# abrir http://localhost:8000
```

## Personalizar

- Texto e subtítulo: dentro de `<h1>` e `<p class="lead">` no `index.html`
- Cores: variáveis `--teal` e `--amber` no topo do `<style>`
- Capa: trocar `capa.jpg` (mesma proporção 760×983)
- Se trocar o nome do PDF, atualize o `href` do botão de download
# soberania_digital_lablivre_ufabc
# soberania_digital_lablivre_ufabc
