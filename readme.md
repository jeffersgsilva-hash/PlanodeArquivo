# Plano de Arquivo — CC 30001660 / 025-2026 (versão GitHub Pages)

Painel do Plano de Arquivo com os vínculos do SharePoint salvos **dentro do próprio repositório**, sem Netlify.

## Estrutura
- `index.html` — o painel (um arquivo só).
- `dados/vinculos_sharepoint.json` — pastas, vínculos, favoritos e URL base (250 itens iniciais).
- `dados/acessos_sharepoint.json` — contador de acessos (criado automaticamente no primeiro clique de quem edita).
- `assets/` — logo.

## Como publicar
1. Crie um repositório (sugestão: `PlanoArquivo`) e envie **o conteúdo desta pasta** (não a pasta em si), mantendo `dados/` ao lado do `index.html`.
2. Settings → Pages → *Deploy from a branch* → `main` / `(root)`.
3. Abra `https://USUARIO.github.io/PlanoArquivo/`. Dono e repositório são detectados pela URL.

Se preferir usar o mesmo repositório do RDO, coloque esta pasta num subdiretório (ex.: `plano-arquivo/`) e, no botão **🔐 GitHub**, mude "Pasta de dados" para `plano-arquivo/dados`.

## Como editar (só você / colaboradores)
- Quem abre o link sem token vê o painel em **modo leitura** (pode pesquisar e abrir os links do SharePoint).
- Para editar: crie um token em GitHub → Settings → Developer settings → Fine-grained tokens, limitado ao repositório, com **Contents: Read and write**. Cole em **🔐 GitHub** → *Testar* → *Salvar e conectar*.
- Cada alteração vira um commit no nome de quem editou (histórico e backup grátis). As gravações esperam 1,5 s para juntar várias mudanças num commit só.
- Se outra pessoa alterou o arquivo no meio tempo, o painel pergunta se você quer sobrescrever ou carregar a versão do GitHub.
- O contador de acessos é enviado em lotes (no máximo 1 commit a cada 30 s) e só por quem tem token.

## Observações
- O repositório é público no GitHub Pages gratuito: os vínculos ficam legíveis por quem souber o endereço do arquivo.
- O token fica salvo só no navegador de quem o colou. Não use em computador compartilhado.
