# figuras
> Perfil de relevância de figuras do acervo: decide quais figuras de um PDF valem chamada ao modelo de visão.
> spec: none

`converter.py` passa esta pasta a `core/tools/pdf/pymupdf --relevance code/docs-ufrpe/.github/figuras`; sem ela, toda figura não decorativa é descrita.
Pesos em `relevance.tsv` editam-se só retreinando (não à mão); formato, critérios de rótulo e retreino em [`SPECS.md`](SPECS.md).

<!-- routing:start -->
## Routing

| File | Description |
|------|-------------|
| [`boilerplate.txt`](boilerplate.txt) | Palavras que o timbre dos documentos da UFRPE repete: a parcela delas no OCR de uma figura é o sinal `boilerplate` de core/tools/pdf/pdf_relevance.py. Uma por linha. |
| [`decorations.txt`](decorations.txt) | Looks (256-bit average hash, hex) of figures labelled decorative by bench/relevance_train.py. |
<!-- routing:end -->
