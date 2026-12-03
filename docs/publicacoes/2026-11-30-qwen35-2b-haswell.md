# Testando `Qwen3.5-2B` (texto e visão) em CPU Haswell (AVX2)

**Resumo:** Avaliamos o modelo multimodal `Qwen3.5-2B` (`unsloth/Qwen3.5-2B-GGUF`, ~1,88 bilhão de parâmetros) em CPU Intel Core i5-4590 (Haswell, AVX2) com 16 GB de RAM DDR3. Na quantização `IQ4_XS` com `ik_llama.cpp` (`-t 3 -tb 4 -rtr`), alcançou **12,05 tokens/s** com **1.361 MiB** de RSS (e 10,36 tokens/s em `Q4_K_M`). Frente ao `Qwen3.5-0.8B`, o 2B corrigiu a aderência ao formato de duas frases (100% contra 0%) e eliminou erros conceituais grosseiros, mas ainda inventou termos no JSON em várias quantizações (sendo `IQ4_XS` a mais coerente), manteve o modo *thinking* inutilizável em 1.200 tokens (111,9 s sem resposta final) e repetiu o erro de OCR "Milheto" → "Milho" em visão (104–139 s por imagem).

| Metadado | Valor |
|---|---|
| **Data** | 30/11/2026 |
| **Versão** | 1.0 |
| **Responsável editorial** | AgroEcoLab (pesquisa independente) |
| **Estado editorial** | Publicado |
| **Classificação** | Experimental |
| **Área de pesquisa** | Modelos compactos e inferência em hardware limitado |

---

## Por que fizemos este teste

O experimento anterior com `Qwen3.5-0.8B` mostrou velocidade alta (~24 tok/s), porém falhas severas de precisão factual e obediência a instruções. Testamos o `Qwen3.5-2B` sob o mesmo protocolo para verificar se dobrar a escala de parâmetros resolve esses problemas mantendo velocidade interativa ($\ge 8$ tok/s) em CPU Haswell.

---

## Ambiente e o que foi testado

| Componente | Especificação |
|---|---|
| **Hardware** | Intel Core i5-4590 @ 3,30 GHz (turbo 3,70 GHz, 4 núcleos físicos / 4 threads, AVX2 + FMA + F16C + BMI2, **sem AVX-512**), 16 GB RAM DDR3, sem GPU |
| **Sistema** | Ubuntu 26.04.1 LTS (Xubuntu), kernel `7.0.0-44-generic` |
| **Engine A** | `ik-llama-server` versão `1` (commit `c9643ae`), build Release com `GGML_NATIVE=ON` (Haswell) |
| **Engine B** | `llama-server` *mainline* `1.1.0-dev` (build `12818`, commit `a38695013`), prebuilt multi-arch |
| **Modelo** | `unsloth/Qwen3.5-2B-GGUF` (arquitetura `qwen35`, 1.882.000.000 parâmetros, 24 camadas, hidden 2.048, Gated DeltaNet + atenção, contexto nativo 262.144, licença Apache-2.0) |
| **Quantizações** | `IQ4_XS` (1.173,0 MB), `Q4_K_M` (1.280,8 MB), `UD-Q4_K_XL` (1.339,8 MB), `Q6_K` (1.575,0 MB) e `Q8_0` (2.012,0 MB) |
| **Projetor de visão** | `mmproj-F16.gguf` (668,2 MB); áudio não suportado pelo modelo (N/A) |

Todos os arquivos tiveram tamanho e SHA-256 verificados contra o manifesto do Hugging Face.

---

## Como os testes foram conduzidos

- **Bateria fixa:** os mesmos quatro prompts em pt-BR (`curta_factual`, `explicacao_tecnica`, `json_estrito` e `visao_diagrama`), com `temperature=0`, `seed=42`, `cache_prompt=false`, contexto 8.192 e `-t 3 -tb 4`.
- **Repetições:** 2 repetições por prompt de texto (mediana); 1 repetição para visão e *thinking* (orçamento 1.200 tokens).
- **Avaliação:** triagem automática complementada por leitura humana de todas as respostas de texto e visão.

---

## Resultados

### 1. Quantizações no `ik-llama-server` (`-t 3 -tb 4 -rtr --cache-ram 0`)

| Quantização | Tam. (MB) | Leitura do prompt (tok/s) | Geração (tok/s) | RSS pico (MiB) | Startup (s) | JSON válido |
|---|---:|---:|---:|---:|---:|---|
| **IQ4_XS** | 1.173,0 | 50,5 | **12,05** | **1.361** | 9,5 | 2/2 |
| **Q4_K_M** | 1.280,8 | 38,9 | 10,36 | 1.464 | 11,5 | 2/2 |
| UD-Q4_K_XL | 1.339,8 | 49,0 | 10,46 | 1.520 | 17,6 | 2/2 |
| Q6_K | 1.575,0 | 44,4 | 9,12 | 1.744 | 18,5 | 2/2 |
| Q8_0 | 2.012,0 | 63,2 | 7,67 | 2.160 | 28,0 | 2/2 |

### 2. Comparativo de engines (`ik` vs. *mainline*, sequencial)

| Engine | Quantização | Leitura do prompt (tok/s) | Geração (tok/s) | RSS pico (MiB) | Startup (s) |
|---|---|---:|---:|---:|---:|
| `ik` | Q4_K_M | 38,9 | 10,36 | **1.464** | 11,5 |
| *mainline* | Q4_K_M | **49,9** | **10,69** | 1.970 | 11,1 |
| **`ik`** | Q8_0 | **63,2** | **7,67** | 2.160 | 28,0 |
| *mainline* | Q8_0 | 38,5 | 7,36 | 2.174 | 25,1 |

*Nota:* o `ik` em `Q4_K_M` rodou durante o pico de carga do sistema (*load* 8,05), enquanto o *mainline* rodou posteriormente com carga menor.

### 3. Modo *thinking* (`Q4_K_M`, `ik`)

Com orçamento de **1.200 tokens**, o modelo consumiu todo o limite em raciocínio em inglês (4.672 caracteres, `finish_reason=length`, **111,9 s** de parede) e retornou `content` vazio (0 caracteres).

### 4. Visão (`Q4_K_M` + `mmproj-F16`, 866 tokens de prompt)

| Engine | Leitura do prompt (tok/s) | Geração (tok/s) | Tempo total (s) | Tokens gerados | Finalização | RSS pico (MiB) | Termos OCR |
|---|---:|---:|---:|---:|---|---:|---|
| *mainline* | **18,19** | 8,85 | **104,1** | 500 | `length` | **2.843,9** | 7/8 |
| `ik` | 9,28 | **10,43** | 139,4 | 480 | `stop` | 2.914,8 | 7/8 |

O `ik` completou a resposta (`stop`), enquanto o *mainline* truncou em 500 tokens (`length`). Ambas as engines leram **"Milheto" como "Milho"**.

### 5. Avaliação qualitativa observada

- **Instrução de 2 frases:** **100% de aderência** em todas as quantizações e engines (frente a 0% no 0.8B).
- **Precisão factual:** eliminou o erro de confundir cobertura morta com queimada; `IQ4_XS` apresentou a definição mais precisa de adubação verde (*"plantas vivas, como leguminosas, para fixar nitrogênio"*).
- **JSON estrito:** 100% válido na sintaxe, mas com invenção de termos em várias quantizações (`Q4_K_M` gerou *"Rotaviragem"*, *"Jardim de Bermoletas"*, *"Pirâmide de Cultivos"*; `Q8_0` gerou *"Rotavulcão"*, *"Rotavulcanização"*). Apenas `IQ4_XS` e `Q6_K` evitaram neologismos absurdos.

---

## O que explica esses resultados

- **Custo proporcional à escala:** saltar de 0,75B para 1,88B reduziu o *decode* em ~2,2–2,4× e dobrou o uso de RAM, refletindo o aumento direto de pesos trafegados na memória DDR3.
- **Não monotonicidade entre bits e qualidade semântica:** `IQ4_XS` (4,94 bpw com *imatrix*) superou `Q4_K_M` e `Q8_0` na coerência do JSON e da resposta curta, indicando que nesta amostra a calibração de *imatrix* foi mais relevante que a largura de bits isolada.
- **Persistência do loop de *thinking*:** assim como no 0.8B, a capacidade de 2B não foi suficiente para encerrar a cadeia de raciocínio dentro de 1.200 tokens.

---

## Limitações do experimento

- **Sem crosscheck em janela isolada:** o *load average* variou de 4,4 a 8,1, o que pode ter subestimado o desempenho do `ik` em `Q4_K_M` frente ao *mainline*.
- **Amostra pequena:** 2 repetições em texto, 1 em visão/*thinking*, e apenas um prompt JSON determinístico por configuração.
- **Imagem sintética e contexto de 8k:** não cobre fotos reais nem janelas longas até 262k.

---

## Conclusão e decisão prática

O `Qwen3.5-2B` representa um salto claro de aderência e qualidade textual frente ao 0.8B mantendo velocidade interativa (~10–12 tok/s em texto), mas ainda exige cautela semântica em JSON e não resolve OCR de termos técnicos nem o modo *thinking*.

**Diretrizes adotadas no laboratório:**

- **Configuração recomendada (texto):** `IQ4_XS` no `ik-llama-server` (`-c 8192 -t 3 -tb 4 -rtr --cache-ram 0`, `thinking` desligado), entregando **~12,05 tok/s** e **~1,36 GiB de RSS**.
- **Thinking:** não utilizar (inutilizável, 111,9 s sem resposta).
- **Visão:** viável apenas para triagem assíncrona (104–139 s) e não confiável para OCR técnico sem revisão.

---

## Referências e arquivos associados

- Modelo base: `unsloth/Qwen3.5-2B-GGUF` (licença Apache-2.0).
- Engines: `ik_llama.cpp` (commit `c9643ae`) e `llama.cpp` *mainline* (build `12818`, commit `a38695013`).
- Registro técnico interno completo: `pesquisas/laboratorio/2026-11-30-bench-qwen3.5-2b-i5-4590-avx2.md` (não incluído no site estático).

---

## Histórico de versões

| Versão | Data | Descrição |
|---|---|---|
| 1.0 | 30/11/2026 | Versão inicial formatada para publicação editorial a partir do relatório experimental de laboratório. |
