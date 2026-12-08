# docs-ufrpe
> Documentos oficiais da UFRPE em Markdown, um setor por vez, cada um com a fonte oficial e a data de captura.
> goal: none
> spec: none

**O original manda; o Markdown é para ler e buscar.** Todo documento leva frontmatter (`description`, `origin`, `origin_checked`, `sha256`); originais binários (PDF/DOC/DOCX) e dados pessoais não entram no git.
Regras de escopo, pipeline (`converter.py`, `descrever.py`), espelho `ctresb/leis`, busca/site (`ufrpe.pages.dev/docs` via `publicar.py`) e censo: [`SPECS.md`](SPECS.md) · [`README.md`](README.md) · [`ISSUES.md`](ISSUES.md).

<!-- routing:start -->
## Routing

| Subdirectory | Description |
|--------------|-------------|
| [`calendarios/`](calendarios/CONTEXT.md) | Calendários da UFRPE em vigor: as datas do ano letivo de cada nível de ensino. Cada um vale para o período no nome. |
| [`modelos/`](modelos/CONTEXT.md) | Formulários e requerimentos oficiais em Markdown, tabelas preservadas; o original editável (.doc/.docx) fica no Drive, no mesmo caminho. |
| [`normas/`](normas/CONTEXT.md) | Resoluções do CONSU/CEPE e instruções normativas da UFRPE: atos gerais, com força de regra. Os atos federais que elas aplicam ficam em `federais/`. |
| [`orientacoes/`](orientacoes/CONTEXT.md) | Ofícios-circulares, pareceres, notas, manuais e mapas de processo: dizem como aplicar a regra, não a criam. Cada um vale pelo que diz e por quem assina. |
| [`tabelas/`](tabelas/CONTEXT.md) | Tabelas da PROGEPE: vencimentos do Magistério Superior e correlação de classes. Cada uma vale para o período no nome. |

| File | Interface | API | Description |
|------|-----------|-----|-------------|
| [`ISSUES.md`](ISSUES.md) | — | — | O que sabemos que ainda não está certo neste acervo: primeiro as pendências escritas à mão, e cada número medido dentro do seu próprio bloco gerado. |
| [`README.md`](README.md) | — | — | Documentos oficiais da UFRPE em Markdown, cada um com o link oficial e a data de captura. |
| [`ROADMAP.md`](ROADMAP.md) | — | — | A v1 é toda a documentação, sem exceção (Lucas, 23/11/2026): todo documento que o censo marca como "entra" convertido, e toda pendência do ISSUES.md fechada; a que depende de terceiros fecha com o pedido feito e registrado (Lucas, 25/11/2026). Um setor por rodada do `converter.py`, com o escopo já listado no censo. |
| [`site/busca.js`](site/busca.js) | [`site/busca.d.ts`](site/busca.d.ts) | `dobra`, `perto`, `parecida`, `carregar`, `pontuar` | busca.js — a caixa "Buscar nos documentos" do docs-ufrpe: lê o busca.json do deploy, acha sem acento nem maiúscula, tolera um erro de digitação e destaca o termo no documento aberto. |
| [`site/jsconfig.json`](site/jsconfig.json) | — | — | Diz ao editor que o viewer.js do docs-ufrpe é JavaScript de navegador, sem checagem de tipos. |
| [`site/viewer.css`](site/viewer.css) | — | — | viewer.css — a cara do docs-ufrpe: faixa azul-marinho oficial (#1b2d4f) com o brasão em negativo, Work Sans, listas só com linhas horizontais. |
| [`site/viewer.js`](site/viewer.js) | [`site/viewer.d.ts`](site/viewer.d.ts) | `antigo`, `copiar` | viewer.js — realça a página pronta do docs-ufrpe (gerada no deploy por .github/scripts/paginas.py): liga a busca, o botão de copiar o texto para IA e o destaque do termo buscado; um link antigo ?doc= vai para a página nova. |
<!-- routing:end -->
