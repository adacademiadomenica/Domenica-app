# Academia Domênica — app do aluno e do professor

App da Academia Domênica (ainda sem login real: os dados ficam só no aparelho enquanto o app está aberto).

## Como publicar no GitHub Pages
1. Crie um repositório novo no GitHub (ex.: `academia-domenica`), público.
2. Clique em **Add file › Upload files** e arraste TODOS os arquivos desta pasta (não a pasta em si).
3. Clique em **Commit changes**.
4. Vá em **Settings › Pages**, em "Branch" escolha `main` e `/ (root)` e clique em **Save**.
5. Em 1 a 2 minutos o app fica em `https://SEU-USUARIO.github.io/academia-domenica/`.

No celular, abra o link e use "Adicionar à tela inicial" para instalar como app.

## Arquivos
- `index.html` — o app (todas as telas)
- `manifest.json` e `sw.js` — fazem o app poder ser instalado no celular
- `logo.png`, `icon-192.png`, `icon-512.png` — logo e ícones

## Próxima etapa
Ligar ao Supabase: login real de aluno e professor, e salvar treinos, reservas e avaliações.
