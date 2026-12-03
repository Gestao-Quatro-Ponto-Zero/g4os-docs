# Revisão da documentação pública · dezembro de 2026

A revisão usa o desktop público **0.99.558** e o front **0.2.615**, publicado em 2 de dezembro. A assinatura do manifesto e o SHA-256 do bundle foram conferidos. O aplicativo rodou em um perfil isolado no macOS com serviços locais de demonstração, uma organização fictícia e conteúdo preparado para os guias.

## Evidências

- [Matriz de cobertura](coverage.json) registra commits, páginas, arquivos de imagem, referências, dimensões, hashes, origem e decisão editorial. Inclui as 82 capturas que já existiam, as treze novas, os 20 exemplos visuais e as três imagens incorporadas a `landing.html`.
- [Links para o app](december-deep-links.json) registra os 43 destinos exercitados no Electron. Foram conferidos 23 destinos visíveis e 20 sessões com texto idêntico ao pedido codificado e sem registro de mensagem enviada. Os links de Configurações anunciam Geral ou ensinam a escolher a subpágina correspondente. O de Contexto orienta a selecionar a seção dentro de Empresa.
- O Navegador abriu uma página local no painel. Um deck fictício abriu no editor nativo com **PowerPoint editável** no menu de exportação. O Histórico de versões de Documentos foi aberto após salvar duas edições.
- As capturas mostram o produto em macOS, português e tema claro. As novas e renovadas foram examinadas em tela e exportadas sem metadados de captura. Respostas, documentos, organização e itens do catálogo de demonstração usam dados fictícios. Imagens que perderam a referência nas páginas foram preservadas no repositório para manter seus endereços.
- Os guias de catálogos orientam a consultar opções e permissões no próprio app. O arquivo [gateway-models.json](gateway-models.json) registra a revisão anterior e serve como referência histórica.

## Verificação

- `npx mint validate` valida conteúdo e executa a compilação estrita por padrão.
- `npx mint broken-links --check-anchors --check-redirects` confere links, âncoras e redirecionamentos do site.
- `git diff --check` confere o diff.
- A prévia foi aberta em todas as 82 rotas listadas na navegação, mais nove verificações em largura de 390 px. Foram verificados resposta do servidor, título, carregamento de imagens e transbordamento da página.

A migração trouxe um workspace e uma conversa fictícios da versão anterior. Em Automações, uma tag de demonstração acionou **Log de evento** e a execução apareceu no histórico.

## Limites

Os links foram acionados pelo evento de navegação do Electron. O teste cobre o tratamento pelo desktop e a tela aberta em um perfil de demonstração no macOS. Autenticação no ambiente real, publicação de itens, chamadas de voz e integrações cobradas exigem as respectivas contas ou serviços. As imagens de Plano e uso mantidas como referência histórica estão identificadas na documentação.

Mudanças vistas na staging em fila de Galts, aprovação de skills da empresa, políticas de uso e leitura de anexos ficam fora desta revisão até confirmação na versão pública. A busca da prévia pede login no Mintlify.

As evidências de outubro continuam em [october-validation.json](october-validation.json), [authenticated-shell-validation.json](authenticated-shell-validation.json) e na versão anterior de `coverage.json`, no commit `f318e1d`.
