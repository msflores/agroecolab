# Família Qwen3.5 (`0.8B` a `9B`) em CPU Haswell (AVX2): comparativo consolidado

**Resumo:** Consolidamos os resultados da família multimodal `Qwen3.5` (`unsloth/Qwen3.5-{0.8B,2B,4B,9B}-GGUF`) avaliada sob o mesmo protocolo em CPU Intel Core i5-4590 (Haswell, AVX2) e 16 GB de RAM DDR3. Entre 0,8B e 9B, observou-se uma curva limpa e previsível: a cada dobra aproximada de parâmetros, a velocidade de geração caiu aproximadamente pela metade (**24,34 → 10,36 → 5,34 → 3,10 tokens/s** em `Q4_K_M` no `ik_llama.cpp`) e o consumo de RAM dobrou (**750 MiB → 1,46 GiB → 3,08 GiB → 5,89 GiB**). Em contrapartida, a qualidade evoluiu monotonicamente: `2B` corrigiu a obediência a duas frases (100%), `4B` eliminou neologismos no JSON e acertou o OCR de **"Milheto"** (8/8), e apenas o `9B` concluiu o modo *thinking* com resposta final (**191 s**).

| Metadado | Valor |
|---|---|
| **Data** | 01/12/2026 *(testes entre 30/11 e 01/12/2026)* |
| **Versão** | 1.0 |
| **Responsável editorial** | AgroEcoLab (pesquisa independente) |
| **Estado editorial** | Publicado |
| **Classificação** | Experimental |
| **Área de pesquisa** | Modelos compactos e inferência em hardware limitado |

---

## Por que fizemos este teste

Avaliar uma única família arquitetural (`qwen35`, licença Apache-2.0) em quatro degraus de escala (`0.8B`, `2B`, `4B` e `9B`) permite isolar o efeito do tamanho do modelo sobre a banda de memória DDR3, o custo de visão (`mmproj-F16`), o comportamento do modo *thinking* e a confiabilidade semântica em tarefas agroecológicas em português brasileiro.

---

## Ambiente e o que foi testado

| Componente | Especificação |
|---|---|
| **Hardware** | Intel Core i5-4590 @ 3,30 GHz (4 núcleos / 4 threads, AVX2 + FMA + F16C + BMI2, **sem AVX-512**), 16 GB RAM DDR3, sem GPU |
| **Sistema** | Ubuntu 26.04.1 LTS (Xubuntu), kernel `7.0.0-44-generic` |
| **Engine A** | `ik-llama-server` versão `1` (commit `c9643ae`), build Release com `GGML_NATIVE=ON`, `-t 3 -tb 4 -rtr --cache-ram 0` |
| **Engine B** | `llama-server` *mainline* `1.1.0-dev` (build `12818`, commit `a38695013`), prebuilt multi-arch |
| **Modelos** | [`Qwen3.5-0.8B`](2026-11-30-qwen35-0-8b-haswell.md) (~0,75B), [`Qwen3.5-2B`](2026-11-30-qwen35-2b-haswell.md) (~1,88B), [`Qwen3.5-4B`](2026-12-01-qwen35-4b-haswell.md) (4,206B) e [`Qwen3.5-9B`](2026-12-01-qwen35-9b-haswell.md) (8,954B) |
| **Modalidades** | Texto + Visão (`mmproj-F16.gguf`: 205 MB no 0.8B, 668 MB no 2B, 672 MB no 4B, 0,92 GB no 9B); áudio = N/A |

---

## Como os testes foram conduzidos

Todos os quatro modelos passaram pela mesma bateria fixa (`curta_factual`, `explicacao_tecnica`, `json_estrito` e `visao_diagrama`), com `temperature=0`, `seed=42`, `cache_prompt=false` e contexto de **8.192 tokens**, além de testes de *thinking* (orçamento até 1.200 tokens) e comparação entre `ik` e *mainline*.

---

## Resultados

### 1. Escala completa da família em texto (`ik-llama-server`, `-t 3 -tb 4 -rtr`)

| Modelo | Parâmetros | `Q4_K_M` Geração (tok/s) | `Q4_K_M` Prompt (tok/s) | `Q4_K_M` RSS (MiB) | Startup `Q4_K_M` | Melhor quant (`ik`) |
|---|---:|---:|---:|---:|---:|---|
| [`Qwen3.5-0.8B`](2026-11-30-qwen35-0-8b-haswell.md) | 0,75B | **24,34** | **125,6** | **750** | 1,06 s | `Q4_K_M` (24,34 tok/s) |
| [`Qwen3.5-2B`](2026-11-30-qwen35-2b-haswell.md) | 1,88B | 10,36 | 38,9 | 1.464 | 11,5 s | `IQ4_XS` (**12,05** tok/s, 1.361 MiB) |
| [`Qwen3.5-4B`](2026-12-01-qwen35-4b-haswell.md) | 4,21B | 5,34 | 20,9 | 3.083 | 26,2 s | `Q4_K_M` (5,34 tok/s; `IQ4_XS` falhou JSON) |
| [`Qwen3.5-9B`](2026-12-01-qwen35-9b-haswell.md) | 8,95B | 3,10 | 11,5 | 5.887 | 64–93 s | `IQ4_XS` (**3,38** tok/s, 5.399 MiB) |

### 2. Comparativo de qualidade, visão e *thinking*

| Modelo | 2 frases (`curta_factual`) | JSON válido / semântico | *Thinking* (1.200 tokens) | Visão `ik` (tempo / OCR) | Visão *mainline* (tempo / OCR) |
|---|---|---|---|---|---|
| [`Qwen3.5-0.8B`](2026-11-30-qwen35-0-8b-haswell.md) | 0% | 100% / inconsistente | vazio (`length`, 49,9 s) | 51,2 s / 7/8 (`length`) | 40,2 s / 7/8 (`stop`) |
| [`Qwen3.5-2B`](2026-11-30-qwen35-2b-haswell.md) | **100%** | 100% / inventava termos (exceto `IQ4_XS`) | vazio (`length`, 111,9 s) | 139,4 s / 7/8 (`stop`) | 104,1 s / 7/8 (`length`) |
| [`Qwen3.5-4B`](2026-12-01-qwen35-4b-haswell.md) | **100%** | 71% (4/14 sem `}`) / **correto** | vazio (`length`, 259,9 s) | 236,4 s / **8/8** (`length`) | 185,0 s / **8/8** (`length`) |
| [`Qwen3.5-9B`](2026-12-01-qwen35-9b-haswell.md) | **100%** | **100% / correto** | **conclui (`stop`, 775 tok, 191 s)** | 257,1 s / **8/8** (`length`) | 219,4 s / **8/8** (`stop`) |

### 3. `ik-llama-server` vs. *mainline* (`Q4_K_M` texto)

- No `0.8B`, `4B` e `9B`, o `ik` foi mais rápido no *decode* (+4% a +13%) e consumiu significativamente menos RAM (−19% a −31%).
- No `2B`, o *mainline* ficou ligeiramente à frente em velocidade sequencial (10,69 vs. 10,36 tok/s), mas em janela de maior carga para o `ik` e com +35% de RSS no *mainline*.
- Em visão, o *mainline* entregou melhor *prefill* nos quatro tamanhos, embora com consumo de RAM maior no `4B` e no `9B` (chegando a 9.741 MiB no `9B`).

---

## O que explica esses resultados

- **Parede da DDR3:** como cada token gerado exige varrer os pesos da memória, dobrar o modelo reduz o *decode* quase exatamente à metade em todos os degraus.
- **Limiar de capacidade em português e OCR:** abaixo de `4B`, o modelo ainda confunde termos agroecológicos ou lê "Milheto" como "Milho". A partir de `4B`, a precisão semântica e o OCR estabilizam.
- **Limiar de *thinking*:** `0.8B`, `2B` e `4B` entram em loop de raciocínio em inglês sem emitir resposta final em 1.200 tokens; apenas o `9B` alcança capacidade para fechar a cadeia de pensamento e responder.

---

## Limitações do experimento

- **Execução sequencial:** os quatro tamanhos foram avaliados em sessões distintas sob carga variável do desktop (*load average* entre 1,5 e 8,1).
- **Amostra:** 2 repetições para texto, 1 para visão/*thinking*, e contexto fixado em 8.192 tokens sobre imagem sintética de diagrama.

---

## Conclusão e decisão prática

A família `Qwen3.5` oferece um trade-off claro em CPU Haswell, mas recomenda-se escolher o degrau conforme a tarefa:

- **Triagem rápida e testes de estrutura JSON:** [`Qwen3.5-0.8B`](2026-11-30-qwen35-0-8b-haswell.md) (`Q4_K_M`, ~24,3 tok/s), nunca sem revisão factual.
- **Uso interativo equilibrado em texto:** [`Qwen3.5-2B`](2026-11-30-qwen35-2b-haswell.md) (`IQ4_XS`, ~12,05 tok/s, ~1,36 GiB).
- **Qualidade textual e OCR de "Milheto":** [`Qwen3.5-4B`](2026-12-01-qwen35-4b-haswell.md) (`Q4_K_M`, ~5,34 tok/s; visão assíncrona em ~3–4 min).
- **Tarefas em lote com *thinking* funcional:** [`Qwen3.5-9B`](2026-12-01-qwen35-9b-haswell.md) (`IQ4_XS`, ~3,38 tok/s; *thinking* em 191 s).

---

## Referências e arquivos associados

- Relatórios individuais publicados: [`Qwen3.5-0.8B`](2026-11-30-qwen35-0-8b-haswell.md), [`Qwen3.5-2B`](2026-11-30-qwen35-2b-haswell.md), [`Qwen3.5-4B`](2026-12-01-qwen35-4b-haswell.md) e [`Qwen3.5-9B`](2026-12-01-qwen35-9b-haswell.md).
- Registros técnicos internos completos (não incluídos no site estático):
  - `pesquisas/laboratorio/2026-11-30-bench-qwen3.5-0.8b-i5-4590-avx2.md`
  - `pesquisas/laboratorio/2026-11-30-bench-qwen3.5-2b-i5-4590-avx2.md`
  - `pesquisas/laboratorio/2026-12-01-bench-qwen3.5-4b-i5-4590-avx2.md`
  - `pesquisas/laboratorio/2026-12-01-bench-qwen3.5-9b-i5-4590-avx2.md`

---

## Histórico de versões

| Versão | Data | Descrição |
|---|---|---|
| 1.0 | 01/12/2026 | Síntese comparativa editorial dos quatro modelos avaliados da família Qwen3.5. |
