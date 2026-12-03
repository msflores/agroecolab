# Testando `Gemma 4 E4B it` (texto e visão) em CPU Haswell (AVX2)

**Resumo:** Avaliamos o modelo multimodal `Gemma 4 E4B it` (`unsloth/gemma-4-E4B-it-GGUF`, 7,518 bilhões de parâmetros no arquivo / ~4,5B efetivos) em CPU Intel Core i5-4590 (Haswell, AVX2) e 16 GB de RAM DDR3. Em `IQ4_XS` no `ik_llama.cpp`, entregou **5,55 tokens/s** de geração e **5.103 MiB** de RSS (5,30 tok/s em `Q4_K_M`, ~5% mais rápido e 25% menos RAM que o *mainline*). Concluiu o modo *thinking* em **93,6 s** (`stop`) e obteve **6/6 termos** na explicação técnica (melhor cobertura temática da bancada), além de OCR 8/8 no *mainline* em 133,3 s. Frente ao `Gemma 4 E2B`, porém, quase dobrou o custo de tempo e memória sem ganho proporcional em português nesta bateria.

| Metadado | Valor |
|---|---|
| **Data** | 01/12/2026 |
| **Versão** | 1.0 |
| **Responsável editorial** | AgroEcoLab (pesquisa independente) |
| **Estado editorial** | Publicado |
| **Classificação** | Experimental |
| **Área de pesquisa** | Modelos compactos e inferência em hardware limitado |

---

## Por que fizemos este teste

Após os resultados expressivos do `Gemma 4 E2B`, avaliamos o degrau superior `E4B` (~4,5B parâmetros efetivos) sob o mesmo protocolo para medir se a profundidade técnica justificaria a redução de velocidade e o aumento de memória em Haswell DDR3.

---

## Ambiente e o que foi testado

| Componente | Especificação |
|---|---|
| **Hardware** | Intel Core i5-4590 @ 3,30 GHz (4 núcleos AVX2 / FMA / F16C, **sem AVX-512**), 16 GB RAM DDR3, sem GPU |
| **Engine A** | `ik-llama-server` versão `1` (commit `c9643ae`) |
| **Engine B** | `llama-server` *mainline* `1.1.0-dev` (build `12818`, commit `a38695013`) |
| **Modelo** | `unsloth/gemma-4-E4B-it-GGUF` (7,518 B parâmetros no arquivo, ~4,5 B efetivos, 42 camadas, hidden 2.560, contexto nativo 131.072, licença Apache-2.0) |
| **Quantizações** | `IQ4_XS`, `Q4_K_M`, `UD-Q4_K_XL` (`Q6_K`/`Q8_0` não baixados; SHA-256 verificados contra o HF) |
| **Modalidades** | Texto + imagem (`mmproj-F16.gguf`, 990 MB); áudio suportado pelo modelo, não exercitado pela bateria |

---

## Como os testes foram conduzidos

Mesmo protocolo padrão (`curta_factual`, `explicacao_tecnica`, `json_estrito` e `visao_diagrama`), `temperature=0`, `seed=42`, contexto 8.192 e `-t 3 -tb 4` (`-rtr --cache-ram 0` no `ik`).

---

## Resultados

### 1. Texto (`ik` vs. *mainline*)

| Quantização | Engine | Leitura do prompt (tok/s) | Geração (tok/s) | RSS pico (MiB) |
|---|---|---:|---:|---:|
| **IQ4_XS** | `ik` | **35,0** | **5,55** | **5.103** |
| Q4_K_M | `ik` | 30,8 | 5,30 | 5.353 |
| UD-Q4_K_XL | `ik` | 32,0 | 5,01 | 5.495 |
| Q4_K_M | *mainline* | 29,8 | 5,04 | 7.149 |

Todas as execuções de texto ficaram `ok`. O `ik` foi ~5% mais rápido e usou **25% menos RAM** que o *mainline* em `Q4_K_M`.

### 2. Modo *thinking* (`Q4_K_M`, `ik`)

Quarto modelo da bancada com *thinking* funcional: gerou **479 tokens** (`finish_reason=stop`), 1.665 caracteres de raciocínio e resposta final de 275 caracteres em 2 frases em **93,6 s** (contra ~12 s no modo *non-thinking*).

### 3. Visão (`Q4_K_M` + `mmproj-F16`)

| Engine | Leitura do prompt (tok/s) | Geração (tok/s) | Tempo total (s) | Tokens | Termos OCR | RSS pico (MiB) |
|---|---:|---:|---:|---|---|---:|
| `ik` | **18,1** | **5,13** | **114,2** | 500 (`length`) | 7/8 (perdeu "crotalária") | **6.046** |
| ***mainline*** | 15,1 | 4,71 | 133,3 | 500 (`length`) | **8/8** | 8.474 |

Ambas acertaram **"Milheto"**. O *mainline* acertou 8/8 termos, enquanto o `ik` perdeu "crotalária" (7/8).

### 4. Qualidade textual observada

- **Instrução de 2 frases:** 100% de aderência.
- **JSON estrito:** 100% válido, com práticas corretas (*"Rotação de Culturas"*, *"Plantio de Cobertura"*, *"Controle Biológico de Pragas"*).
- **Explicação técnica:** atingiu **6/6 termos esperados** com `finish=stop` — a cobertura temática mais completa da bancada.

---

## O que explica esses resultados

- **Comparação direta E2B × E4B:** passar de ~2,3B para ~4,5B efetivos cortou o *decode* quase pela metade (9,90 → 5,30 tok/s no `Q4_K_M`), elevou a RAM de 3,26 GiB para 5,35 GiB e quase triplicou o tempo de *thinking* (33 s → 94 s). O ganho concentrou-se na profundidade da explicação técnica (6/6 vs. 3/6 termos).

---

## Limitações do experimento

- **Quantizações restritas:** `Q6_K` e `Q8_0` não foram baixados.
- **Visão truncada** em 500 tokens em ambas as engines.
- **Áudio não testado** e avaliação restrita à bateria padrão em contexto 8.192.

---

## Conclusão e decisão prática

Embora tenha entregue a explicação técnica mais completa da bancada, o `Gemma 4 E4B it` quase dobra o custo computacional do `E2B` sem ganho proporcional nas tarefas curtas e de JSON, sendo mais indicado quando profundidade textual superar a necessidade de interatividade.

**Diretrizes adotadas no laboratório:**

- **Configuração recomendada (texto):** `IQ4_XS` no `ik-llama-server` (`-c 8192 -t 3 -tb 4 -rtr --cache-ram 0`) — **5,55 tok/s** e **~5,1 GiB de RSS**.
- **Visão:** preferir o *mainline* para OCR completo (133 s, 8/8 termos, ~8,5 GiB de RAM) ou `ik` para menor consumo de memória (114 s, ~6,0 GiB).
- **Thinking:** utilizável apenas de forma assíncrona (94 s).

---

## Referências e arquivos associados

- Modelo base: `unsloth/gemma-4-E4B-it-GGUF` (licença Apache-2.0).
- Engines: `ik_llama.cpp` (commit `c9643ae`) e `llama.cpp` *mainline* (build `12818`, commit `a38695013`).
- Registro técnico interno completo: `pesquisas/laboratorio/2026-12-01-bench-gemma4-e4b-i5-4590-avx2.md` (não incluído no site estático).

---

## Histórico de versões

| Versão | Data | Descrição |
|---|---|---|
| 1.0 | 01/12/2026 | Versão inicial formatada para publicação editorial a partir do relatório experimental de laboratório. |
