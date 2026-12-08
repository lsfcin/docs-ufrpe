# figuras — Specs
> Uso, arquivos do perfil de relevância de figuras e procedimento de retreino.

- **Uso:** [`converter.py`](../scripts/converter.py) já passa `--relevance code/docs-ufrpe/.github/figuras` a `core/run tools/pdf/pymupdf <pdf>`. À mão, use a mesma flag; sem ela, a ferramenta descreve toda figura não decorativa (mais lento e descreve o que este perfil pularia). Formato do perfil no cabeçalho de [`pdf_relevance.py`](../../../../core/tools/pdf/pdf_relevance.py).
- **Arquivos:** `relevance.tsv` (pesos e limiar treinados em 366 figuras de 48 PDFs do acervo em 25/11/2026; sensibilidade 0,982 fora da amostra, 58% das figuras puladas), `decorations.txt` (hashes hex dos brasões e logos rotulados decorativos) e `boilerplate.txt` (palavras repetidas do timbre).
- **Critério de rótulo:** relevante é o que texto e OCR não entregam (tela, fluxograma, organograma, tabela ou formulário em imagem, ícone citado em tutorial); brasão, logo, QR, assinatura e foto de capa não entram.
- **Retreinar** (rótulos e recortes locais em `.vigia/relevancia/v2/`): corrigir `labels.tsv` com `core/run tools/pdf/bench/relevance_sheet.py code/docs-ufrpe/.vigia/relevancia/v2 code/docs-ufrpe/.github/figuras` e depois rodar `core/run tools/pdf/bench/relevance_train.py code/docs-ufrpe/.vigia/relevancia/v2 --write code/docs-ufrpe/.github/figuras`. Nunca edite pesos à mão.
