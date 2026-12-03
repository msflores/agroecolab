# Testando `Aion-1.0-Instruct-2.3B` (build customizado) em CPU Haswell (AVX2)

**Resumo:** Avaliamos o modelo textual `Aion-1.0-Instruct-2.3B` (`Xylolabs/Aion-1.0-Instruct-2.3B-GGUF`, baseado em `microsoft/Aion-1.0-Instruct-2.3B`, arquitetura `aion`) em CPU Intel Core i5-4590 (Haswell, AVX2) e 16 GB de RAM DDR3, utilizando uma build customizada do `llama.cpp` com o patch da arquitetura `aion`. Em `IQ4_XS`, atingiu **11,33 tokens/s** e **2.000 MiB** de RSS (9,48 tok/s em `Q4_K_M`). Contudo, apresentou a pior qualidade de formatação da bancada até o momento: **0% de aderência** ao pedido de duas frases, **0/14 execuções válidas em JSON** (omissão sistemática do `]` de fechamento do array), modo *thinking* inoperante (`reasoning_content=0`) e ausência definitiva de suporte a visão.

| Metadado | Valor |
|---|---|
| **Data** | 01/12/2026 |
| **Versão** | 1.0 |
| **Responsável editorial** | AgroEcoLab (pesquisa independente) |
| **Estado editorial** | Publicado |
| **Classificação** | Experimental (resultado negativo relevante) |
| **Área de pesquisa** | Modelos compactos e inferência em hardware limitado |

---

## Por que fizemos este teste

O `Aion-1.0-Instruct-2.3B` declara suporte a 11 idiomas (incluindo português) e janela de 256k tokens em uma arquitetura própria (`aion`). Avaliamos sua viabilidade operacional (que exigiu compilar um *fork*/patch dedicado do `llama.cpp`) e sua qualidade frente a concorrentes de porte semelhante (`Qwen3.5-2B`, `Gemma 4 E2B` e `SmolLM3-3B`).

---

## Ambiente e o que foi testado

| Componente | Especificação |
|---|---|
| **Hardware** | Intel Core i5-4590 @ 3,30 GHz (4 núcleos AVX2 / FMA / F16C, **sem AVX-512**), 16 GB RAM DDR3, sem GPU |
| **Engine** | `llama.cpp` @ `e4b620af` + `aion-llama.cpp.patch`, compilado nativamente com `GGML_NATIVE=ON` (sem `-rtr`; exigiu desabilitar `LLAMA_USE_PREBUILT_UI` no build) |
| **Modelo** | `Xylolabs/Aion-1.0-Instruct-2.3B-GGUF` (base `microsoft/Aion-1.0-Instruct-2.3B`, arquitetura `aion`, contexto nativo 256k, licença MIT) |
| **Quantizações** | `IQ4_XS`, `Q4_K_M`, `Q5_K_M`, `Q6_K`, `Q8_0` (8,5 GB no total, SHA-256 verificados) |
| **Modalidades** | **Apenas texto** (sem encoder de imagem nem `mmproj` publicado; visão = N/A definitivo) |

---

## Como os testes foram conduzidos

Bateria textual (`curta_factual`, `explicacao_tecnica`, `json_estrito`) via `--engine mainline` apontando para o binário customizado, com `--jinja`, `temperature=0`, `seed=42`, `cache_prompt=false`, contexto 8.192 e `-t 3 -tb 4`, além de teste de *thinking* (`enable_thinking=true`).

---

## Resultados

### 1. Desempenho e triagem por quantização

| Quantização | Geração (tok/s) | Leitura do prompt (tok/s) | RSS pico (MiB) | Triagem (`curta` / `técnica` / `JSON`) |
|---|---:|---:|---:|---|
| **IQ4_XS** | **11,33** | **41,8** | **2.000** | parcial, parcial / ok, ok / falhou, falhou |
| Q4_K_M | 9,48 | 38,4 | 2.267 | parcial, parcial / ok, ok / falhou, falhou |
| Q5_K_M | 8,72 | 37,1 | 2.217 | parcial, parcial / ok, ok / falhou, falhou |
| Q6_K | 7,72 | 34,6 | 2.467 | parcial, parcial / ok, ok / falhou, falhou |
| Q8_0 | 6,56 | 35,2 | 2.858 | parcial, parcial / ok, ok / falhou, falhou |

### 2. Qualidade observada

- **Instrução de 2 frases:** **0%** — todas as respostas curtas vieram em apenas 1 frase (`parcial`).
- **JSON estrito:** **0/14 válidos**. Embora o conteúdo listasse 3 práticas coerentes, todas as respostas terminaram em `}}` sem o `]` de fechamento do array, mesmo com `finish_reason=stop` (não foi truncamento).
- **Explicação técnica:** coerente, atingindo 5/6 termos esperados (`ok`).
- **Modo *thinking*:** com `enable_thinking=true`, gerou `reasoning_content=0` e resposta idêntica à do modo *non-thinking* (37 tokens em 5,3 s), indicando que o template não engajou raciocínio.

---

## O que explica esses resultados

- **Velocidade competitiva, porém bloqueada por formatação:** em `Q4_K_M` (9,48 tok/s) e `IQ4_XS` (11,33 tok/s), a velocidade equivale à do `Qwen3.5-2B` e `Gemma 4 E2B`, mas o erro sistemático de fechamento de JSON (`}}` sem `]`) e a desobediência à contagem de frases inviabilizam uso direto em automações.
- **Dependência de build próprio:** exigir compilação de `llama.cpp` com patch externo aumenta o custo de manutenção frente a arquiteturas já integradas ao *mainline* e ao `ik_llama.cpp`.

---

## Limitações do experimento

- **Build sem `-rtr`:** a compilação baseada no `llama.cpp` com patch não inclui *runtime repacking* (`-rtr`) do `ik_llama.cpp`.
- **Sem ajuste de prompt/template:** não foram testadas variações de *system prompt* ou reparo sintático pós-geração para contornar o erro do `]`.

---

## Conclusão e decisão prática

**Não recomendado para adoção** sem ajuste específico de prompt/template e pós-processamento de JSON. Apesar da velocidade adequada (~9,5–11,3 tok/s) e da explicação técnica coerente, a falha sistemática em JSON (0/14) e na contagem de frases (0%), somada à ausência de visão e à necessidade de build customizado, torna opções como `Gemma 4 E2B` ou `Qwen3.5-2B` superiores na mesma faixa de hardware.

---

## Referências e arquivos associados

- Modelo base: `Xylolabs/Aion-1.0-Instruct-2.3B-GGUF` / `microsoft/Aion-1.0-Instruct-2.3B` (licença MIT).
- Engine: `llama.cpp` (commit `e4b620af`) com `aion-llama.cpp.patch` (script `build_aion_llama.sh` no laboratório).
- Registro técnico interno completo: `pesquisas/laboratorio/2026-12-01-bench-aion-2.3b-i5-4590-avx2.md` (não incluído no site estático).

---

## Histórico de versões

| Versão | Data | Descrição |
|---|---|---|
| 1.0 | 01/12/2026 | Versão inicial formatada para publicação editorial a partir do relatório experimental de laboratório. |
