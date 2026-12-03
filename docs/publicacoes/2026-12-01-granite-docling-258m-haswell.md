# Testando `Granite Docling 258M` (conversão de documentos e OCR) em CPU Haswell (AVX2)

**Resumo:** Avaliamos o modelo especializado em conversão de documentos `Granite Docling 258M` (`ggml-org/granite-docling-258M-GGUF`, `Q8_0` + `mmproj Q8_0`) no `ik-llama-server` em CPU Intel Core i5-4590 (Haswell, AVX2) e 16 GB de RAM DDR3. Testado como substituto viável em GGUF para o `granite-docling-v2-500m` (sem suporte local), apresentou execução técnica rápida — **62,0 a 69,9 tokens/s** e apenas **528 MiB** de RSS (~23–25 s por imagem). Contudo, no diagrama agroecológico sintético da bancada, transcreveu apenas o título e subtítulo com coordenadas espaciais (`<loc_x>`) e deixou as três caixas de conteúdo vazias (**0/8 a 1/8 termos**), sendo inadequado para o OCR da bateria agroecológica.

| Metadado | Valor |
|---|---|
| **Data** | 01/12/2026 |
| **Versão** | 1.0 |
| **Responsável editorial** | AgroEcoLab (pesquisa independente) |
| **Estado editorial** | Publicado |
| **Classificação** | Experimental (resultado negativo relevante para a bateria agroecológica) |
| **Área de pesquisa** | Modelos compactos e inferência em hardware limitado |

---

## Por que fizemos este teste

O `ibm-granite/granite-docling-v2-500m` não possui distribuição GGUF oficial e sua arquitetura (`GraniteDoclingForConditionalGeneration`) não é suportada pelas engines locais avaliadas. Testamos o `ggml-org/granite-docling-258M-GGUF` como alternativa compacta dedicada à conversão de documentos e OCR com coordenadas espaciais (*grounding*), para verificar se ele poderia acelerar a extração de texto de diagramas na CPU Haswell.

---

## Ambiente e o que foi testado

| Componente | Especificação |
|---|---|
| **Hardware** | Intel Core i5-4590 @ 3,30 GHz (4 núcleos AVX2 / FMA / F16C, **sem AVX-512**), 16 GB RAM DDR3, sem GPU |
| **Engine** | `ik-llama-server` versão `1` (commit `c9643ae`), `-t 3 -tb 4 -rtr --cache-ram 0`, `--jinja`, `--mmproj` |
| **Modelo** | `ggml-org/granite-docling-258M-GGUF`: `granite-docling-258M-Q8_0.gguf` (170 MB) + `mmproj-granite-docling-258M-Q8_0.gguf` (99 MB), SHA-256 verificados |
| **Perfil** | Modelo de conversão de documentos/OCR com coordenadas espaciais (não é um assistente conversacional) |

---

## Como os testes foram conduzidos

Foram executados dois prompts de imagem sobre o diagrama agroecológico sintético padrão: `visao_diagrama` (prompt da bateria padrão) e `doc_conversion` (prompt voltado à conversão de documentos), com áudio = N/A.

---

## Resultados

| Prompt | Geração (tok/s) | Leitura do prompt (tok/s) | Tempo total (s) | RSS pico (MiB) | Termos esperados |
|---|---:|---:|---:|---:|---|
| `visao_diagrama` (bateria padrão) | **69,9** | 41,8 | **23,5** | 528 | 0/8 |
| `doc_conversion` (conversão) | 62,0 | 38,5 | 25,4 | 528 | 1/8 |

Ambos os prompts produziram exatamente a mesma saída (106 tokens), emitindo tokens de localização `<loc_x>` com o título e subtítulo do diagrama (*"AGROECOLOGIA: SOLO VIVO"* e *"Práticas que protegem o solo e a biodiversidade"*), mas apenas caixas delimitadoras vazias para as regiões inferiores do infográfico (sem reconhecer "Milheto", "Crotalária" ou demais termos técnicos).

---

## O que explica esses resultados

- **Especialização de domínio:** o Granite Docling emite tags de *layout* e coordenadas espaciais (`<loc_x>`) treinadas para páginas de documentos estruturados (como PDFs escaneados), não para infográficos ou diagramas com caixas e setas onde o texto está embutido em elementos gráficos.
- **Eficiência de porte:** com apenas 258M de parâmetros em `Q8_0`, atingiu o maior *throughput* visual da bancada (~62–70 tok/s e 0,5 GiB de RAM), confirmando viabilidade técnica de execução, embora sem utilidade para este tipo de imagem.

---

## Limitações do experimento

- **Amostra restrita a diagrama sintético:** não foram testados PDFs ou páginas de documentos reais escaneados (domínio nativo do modelo); este resultado negativo aplica-se apenas ao diagrama da bateria agroecológica.
- **Fine-tuning não avaliado** (fora do escopo da bancada de inferência).

---

## Conclusão e decisão prática

O `Granite Docling 258M` rodou com estabilidade e rapidez em CPU Haswell, mas **não tem valor prático para a bateria agroecológica atual** (0/8 a 1/8 termos no diagrama). Para OCR de diagramas e conteúdo agroecológico visual, permanecem recomendados o `Gemma 4 E2B` (8/8 termos em 62 s) e o `Qwen3.5-4B`/`9B` (8/8 termos). Eventual reavaliação do Granite Docling fica condicionada a testes específicos com páginas de documentos/PDFs reais.

---

## Referências e arquivos associados

- Modelo base: `ggml-org/granite-docling-258M-GGUF` (substituto em GGUF do `ibm-granite/granite-docling-v2-500m`).
- Engine: `ik_llama.cpp` (commit `c9643ae`).
- Registro técnico interno completo: `pesquisas/laboratorio/2026-12-01-bench-granite-docling-258m-i5-4590-avx2.md` (não incluído no site estático).

---

## Histórico de versões

| Versão | Data | Descrição |
|---|---|---|
| 1.0 | 01/12/2026 | Versão inicial formatada para publicação editorial a partir do relatório experimental de laboratório. |
