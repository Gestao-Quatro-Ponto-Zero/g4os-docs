# G4 OS Docs

Documentação pública em português para pessoas que usam o G4 OS no trabalho. Os guias explicam como pedir, revisar, organizar e compartilhar entregas sem exigir conhecimento de programação.

A revisão de dezembro usa o desktop público **0.99.558** e o front **0.2.615**. Ela atualiza os links que abrem o aplicativo, a navegação, os guias de uso e as capturas dos fluxos principais. Inclui Galts, App Builder e Hooks de Evento.

As capturas novas usam o aplicativo de produção com conta, workspace e conteúdo de demonstração. O [registro da revisão](.github/docs-audit/README.md) reúne a verificação dos links, a origem das imagens e os limites dos testes.

## Prévia e validação

```bash
npx mint dev --port 3334 --no-open
npx mint validate
npx mint broken-links --check-anchors --check-redirects
```

A busca da prévia local pode exigir autenticação do Mintlify. Isso não impede a revisão das páginas e da navegação. Não coloque credenciais no repositório para habilitá-la.

## Estrutura

- `docs.json`: navegação, idioma, marca e redirecionamentos.
- `getting-started/`: primeira tarefa, criação do workspace e mapa da interface.
- `product/`: conceitos, conexões e entregáveis.
- `support/`: instruções por recurso e ajuda para problemas comuns.
- `use-cases/`: exemplos de trabalho com pedidos que podem ser preparados no app.
- `images/guide/`: interfaces de demonstração e de administração, com identificações ocultadas nas telas de contas autorizadas; componentes com dados simulados são identificados.
- `images/use-cases/`: exemplos visuais originais, identificados como ilustrativos ou calculados dos CSVs de exercício.
- `use-cases/datasets/`: arquivos de exercício; confira as ressalvas nos respectivos casos de uso.
- `.github/docs-audit/`: evidências e limites da revisão editorial, fora da navegação pública.

`landing.html` é uma página independente, fora da navegação Mintlify; seus botões encaminham para a página oficial de download.

## Atualizar um guia

1. Confira o comportamento na versão atual do aplicativo e no contrato do recurso. Registre a referência em `.github/docs-audit/coverage.json`.
2. Escreva pelo objetivo da pessoa: onde abrir, o que fazer, como conferir o resultado e como resolver os erros comuns. Detalhes de infraestrutura pertencem à documentação técnica do produto.
3. Preserve URLs existentes. Quando precisar mover uma página, configure o redirecionamento e atualize os links internos.
4. Prefira capturas do workspace de demonstração. Para contas reais, obtenha autorização e cubra identificações e conteúdo privado com tarjas sólidas antes de salvar a cópia pública. Revise a imagem inteira, inclusive bordas, fundo de diálogos e metadados. Não publique mensagens privadas, tokens, códigos de conexão, caminhos pessoais ou dados identificáveis de clientes. Inclua texto alternativo e explique quando valores refletem uma conta específica.
5. Todo caso de uso deve ter apoio visual: captura real ou exemplo de entrega claramente identificado. Preserve pedidos copiáveis e critérios de revisão; não apresente ilustrações como resultados reais de arquivos ou contas.
6. Confira no catálogo vigente as integrações e opções de IA citadas no guia. Não transforme exemplos de uso em promessas de ações que a conexão não suporta.
7. Execute os dois comandos de validação e revise a prévia, incluindo páginas com imagens, tabelas e pedidos de exemplo.

Os links de casos de uso usam `g4os://action/new-chat?input=…` para abrir um pedido em rascunho. O leitor confere o texto, os anexos e o modo da sessão antes de enviar.

## Marca

O cabeçalho, os favicons e a landing usam o símbolo do G4 OS de `packages/ui/src/g4os-symbol.ts` no repositório do aplicativo. As variantes claro e escuro seguem as cores de `apps/web/src/appearance/styles.css`.

- `logo/light.png` e `logo/dark.png` usam o degradê da marca com fundo transparente.
- `favicon.svg` e `favicon-dark.svg` usam a versão sólida do símbolo, como na barra lateral do aplicativo.
- `landing.html` incorpora os ativos da variante clara para funcionar como página independente.
