# docs-ufrpe — Specs
> Contratos de frontmatter, escopo, conversão, espelho federal, deploy do site e coleta do censo.

## Frontmatter e originais

- Todo `.md` de documento abre com: `description`, `origin` (**sempre o link oficial** num site da UFRPE ou do governo), `origin_checked` (data da conferência) e `sha256` do arquivo nesse link (`null` só nas páginas federais de link). `origin_note` registra, quando preciso, por onde mais o arquivo circulou.
- O original (PDF, DOC, DOCX) não entra no git. Sem link oficial, o documento não entra — única exceção: espelho público no Drive do mantenedor registrado aqui (hoje, nenhum).
- [`.github/scripts/verificar.py`](.github/scripts/verificar.py) confere tudo isso em cada PR; contribuição de terceiros segue [README.md](README.md) § Sugerir correções e documentos (cada PR aberto vira entrada no INBOX até ser resolvido). O mantenedor segue o git flow do workspace (repo aninhado, governado desde 19/11/2026).

## Pastas, espelho federal e conversão

- Uma pasta por tipo de documento (critérios na tabela de roteamento em `CONTEXT.md`). O `CONTEXT.md` de cada pasta é também a página dela no site: abre explicando a seção a quem chega, sem nota de mantenedor.
- Nada que esteja no espelho [ctresb/leis](https://github.com/ctresb/leis) entra aqui (Lucas, 24/11/2026): uma lei federal não ganha documento, só uma linha com link fixado num commit em [§ Leis no espelho](#leis-no-espelho) (referenciada por [`normas/federais/CONTEXT.md`](normas/federais/CONTEXT.md)); o que o espelho não cobre (decreto, portaria, instrução normativa, resolução de órgão federal) entra em texto integral e fica fora do "N de M" do setor que o cita.
- Um setor se converte de uma vez por [`converter.py`](.github/scripts/converter.py), só no workspace do mantenedor: PDF pelo `tools/pdf/pymupdf` com o perfil [`.github/figuras/`](.github/figuras/CONTEXT.md); `.doc`/`.docx` via Google Doc temporário lido de volta por `gdocs read`, mantendo tabelas em Markdown puro (célula mesclada vira célula vazia; o layout fica no original). Federal, planilha e falha vão para `.vigia/fila.tsv`.
- O `description` gravado na conversão é rascunho (`Nome: resto (SETOR).`): [`descrever.py`](.github/scripts/descrever.py) reescreve um documento por chamada com o deepseek (codex de reserva) e a mesma checagem do `verificar.py`.

## Lote e critério de escopo

- **Lote = escopo completo.** Um lote só entra quando todo o escopo foi listado antes de converter: o censo lista o setor inteiro e `converter.py` converte o que ele marca `entra`. O que já está no acervo por setor é a coluna "Convertidos" do README, gerada; a prosa não enumera lotes nem temas, porque é ela que envelhece. Lacunas conhecidas: [ISSUES.md](ISSUES.md).
- **Dentro** (19/11/2026 com o painel; alcance confirmado em 24/11/2026): atividades de aplicação geral, calendários acadêmicos e formulários reusáveis. Vale o alcance, não o site que hospeda — o que vale para toda a UFRPE entra mesmo publicado só por uma unidade (ex.: apêndices da IN GR 01/2024 na UAST), e o que vale só para uma unidade ou departamento fica fora.
- **Fora:** o que abre, conduz ou encerra procedimento específico (edital de concurso, seleção, chamada) e atos sobre pessoas (portarias individuais ou coletivas, processos) — mesmo publicados em boletim, vivem no acervo privado de cada docente.

## Site, busca e NotebookLM

- [ufrpe.pages.dev/docs](https://ufrpe.pages.dev/docs/) publica os `.md` de `main` em HTML + `site/` (CSS, busca e realce) dentro do projeto Cloudflare `ufrpe` (que também serve o montagrade). Um deploy substitui o projeto inteiro: publique só com `academy/administration/ufrpe-sites/publicar.py` (no repo do mantenedor), que monta todas as partes do git; nunca rode `wrangler pages deploy` à mão.
- A busca lê `busca.json`, gerado no deploy por [`.github/scripts/indexar.py`](.github/scripts/indexar.py) (fora do git). A tolerância a erro de digitação só age quando a busca exata não acha nada (medido contra exata e MiniSearch em 18/11/2026); achados vêm agrupados pela pasta aberta, do nível mais fundo ao resto do acervo, com 20 vagas divididas entre os grupos; Enter não abre resultado.
- `indexar.py` grava também `acervo.md` (acervo inteiro numa URL para IA) e volumes `acervo-1.md`…`acervo-N.md` de até 400 mil palavras, cortados entre documentos.
- [`paginas.py`](.github/scripts/paginas.py) grava a página HTML pronta de cada `.md` (`a/b.md` → `/docs/a/b`, pasta → `/docs/pasta/`), além de `/docs/acervo`, páginas de volume e `/docs/todos` (um link por documento para quem só recebeu a raiz); a leitura dispensa JavaScript e `?doc=` antigo redireciona à página nova.
- O caderno público no NotebookLM (`/docs/notebook/`, redirect em `site/_redirects`) importa cada volume (`/docs/acervo-1`…) como fonte, pois recusa URL `.md`, página montada por JS e fonte de 500 mil palavras; a cada release, reimporte os volumes no caderno.

## Rede e censo

- Os servidores UFRPE filtram o User-Agent do curl e não enviam o certificado intermediário: baixe por [`rede.py`](.github/scripts/rede.py), que envia UA de navegador e obtém o intermediário pela URL de AIA de cada servidor (no curl: `-A` de navegador e `--cacert`); nunca desligue a verificação TLS.
- Pipeline do censo: [`fontes.tsv`](fontes.tsv) → [`vigiar.py`](.github/scripts/vigiar.py) → [`censo.tsv`](censo.tsv), triado por [`regras.py`](.github/scripts/regras.py).

## Leis no espelho

Leis federais já cobertas pelo espelho público [ctresb/leis](https://github.com/ctresb/leis) (fixado no commit [c9f21b4](https://github.com/ctresb/leis/tree/c9f21b4ab11aa0d7ca6fe861d75028e94219c2d6), baixado em 13/10/2026) não ganham página em `normas/federais/`:

- [Lei 12.772/2012](https://github.com/ctresb/leis/blob/c9f21b4ab11aa0d7ca6fe861d75028e94219c2d6/federal/leis-ordinarias/2012/lei-12772-2012-12-28.md) (Plano de Carreiras do Magistério Federal, compilado). Depois do espelho, a [Lei 15.367/2026](https://legis.senado.leg.br/norma/42966204) (art. 120) alterou o art. 12, § 5º (comissão da Classe D, Titular, com no mínimo 75% de membros externos, nos termos de ato do MEC) e o art. 14, § 3º, III (24 meses no último nível da classe anterior).
- [Lei 15.141/2025](https://github.com/ctresb/leis/blob/c9f21b4ab11aa0d7ca6fe861d75028e94219c2d6/federal/leis-ordinarias/2025/lei-15141-2025-06-02.md) (reestruturação das carreiras que renomeia as classes do Magistério Superior; texto original sem compilar). A Lei 15.367/2026 (art. 121) muda apenas o art. 214, sem efeito no Magistério Superior. Correlação das classes: [tabela da PROGEPE](tabelas/correlacao-magisterio-superior-2025/correlacao-magisterio-superior-2025.md).
- [Lei 14.965/2024](https://github.com/ctresb/leis/blob/c9f21b4ab11aa0d7ca6fe861d75028e94219c2d6/federal/leis-ordinarias/2024/lei-14965-2024-09-09.md) (normas gerais de concursos públicos, publicada pela PROGEPE).
