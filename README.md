# Academia Domênica — app do aluno, do professor e da gestão

App da Academia Domênica com login real e dados salvos no Supabase (projeto `academia-domenica`).

## Como publicar no GitHub Pages
1. No repositório, clique em **Add file › Upload files** e arraste TODOS os arquivos desta pasta (não a pasta em si).
2. Clique em **Commit changes**.
3. Em **Settings › Pages**, "Branch" deve estar em `main` e `/ (root)`.
4. O app fica em `https://adacademiadomenica.github.io/Domenica-app/`.

No celular, abra o link e use "Adicionar à tela inicial" para instalar como app.

## Primeiro acesso
1. A gestão cria a conta em **Criar conta › Sou gestor**. Só a primeira conta de gestão é criada assim; depois o botão some.
2. Professores criam conta em **Sou professor** e ficam pendentes até a gestão aprovar (CREF e certificado de SBV).
3. Alunos criam conta em **Sou aluno** e já aparecem para os professores e para a gestão.
4. Profissionais cadastrados pela gestão, e alunos cadastrados pelo professor, criam a conta com o mesmo e-mail e já entram ligados ao cadastro.

## Quem vê o quê
- Aluno: só os próprios dados.
- Professor: alunos, anamnese, avaliações, treinos e fotos.
- Gestão: equipe, cadastro dos alunos e financeiro. Não vê dados de saúde.

## Arquivos
- `index.html` — o app (todas as telas)
- `supabase.js` — biblioteca de conexão com o banco (Supabase)
- `qrcode.js` — gera o QR Code do Pix
- `manifest.json` e `sw.js` — fazem o app poder ser instalado no celular
- `logo.png`, `icon-192.png`, `icon-512.png` — logo e ícones

## Ajustes no painel do Supabase (projeto academia-domenica)
- **Authentication › Sign In / Providers › Email**: desligar "Confirm email" para a conta funcionar na hora.
- **Authentication › URL Configuration**: Site URL = `https://adacademiadomenica.github.io/Domenica-app/`
