# Testando `Gemma 4 E2B it` (texto e visão) em CPU Haswell (AVX2)

**Resumo:** Avaliamos o modelo multimodal `Gemma 4 E2B it` (`unsloth/gemma-4-E2B-it-GGUF`, 4,647 bilhões de parâmetros no arquivo / ~2,3B efetivos) em CPU Intel Core i5-4590 (Haswell, AVX2) e 16 GB de RAM DDR3. Na quantização `IQ4_XS` com `ik_llama.cpp`, atingiu **10,88 tokens/s** de geração e **3.145 MiB** de RSS (9,90 tok/s em `Q4_K_M`). Foi o **melhor equilíbrio geral da bancada com visão**: transcreveu corretamente **"Milheto"** (8/8 termos) em apenas **62,3 s** no `ik` (~1/3 do tempo do `Qwen3.5-4B`), concluiu o modo *thinking* com resposta final em **33,4 s** e entregou 100% de aderência às duas frases e JSON válido com práticas corretas.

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

O `Gemma 4 E2B it` é a família de base do experimento *AgroEcoGemma4-E2B* e combina cerca de ~2,3B parâmetros efetivos (com *Per-Layer Embeddings* / PLE) com suporte nativo a texto, imagem e áudio. Avaliamos seu desempenho e qualidade na bancada padronizada para compará-lo diretamente ao `Qwen3.5-2B/4B`, `SmolLM3-3B` e `Bonsai-2-9B` no mesmo hardware.

---

## Ambiente e o que foi testado

| Componente | Especificação |
|---|---|
| **Hardware** | Intel Core i5-4590 @ 3,30 GHz (4 núcleos AVX2 / FMA / F16C, **sem AVX-512**), 16 GB RAM DDR3, sem GPU |
| **Engine A** | `ik-llama-server` versão `1` (commit `c9643ae`) |
| **Engine B** | `llama-server` *mainline* `1.1.0-dev` (build `12818`, commit `a38695013`) |
| **Modelo** | `unsloth/gemma-4-E2B-it-GGUF` (4,647 B parâmetros no arquivo, ~2,3 B efetivos, 35 camadas, hidden 1.536, contexto nativo 131.072, licença Apache-2.0) |
| **Quantizações** | `IQ4_XS`, `Q4_K_M`, `UD-Q4_K_XL` (todos com SHA-256 verificados) |
| **Modalidades** | Texto + imagem (`mmproj-F16.gguf`, 986 MB); áudio suportado pelo modelo, **não testado** (sem prompt de áudio na bateria) |

---

## Como os testes foram conduzidos

Bateria padrão (`curta_factual`, `explicacao_tecnica`, `json_estrito` com 2 repetições + `visao_diagrama` e `thinking` com 1 repetição), `temperature=0`, `seed=42`, contexto 8.192, `-t 3 -tb 4` (`-rtr --cache-ram 0` no `ik`).

---

## Resultados

### 1. Texto (`ik` vs. *mainline*)

| Quantização | Engine | Leitura do prompt (tok/s) | Geração (tok/s) | RSS pico (MiB) |
|---|---|---:|---:|---:|
| **IQ4_XS** | `ik` | **98,1** | **10,88** | **3.145** |
| Q4_K_M | `ik` | 85,2 | 9,90 | 3.262 |
| UD-Q4_K_XL | `ik` | 90,7 | 9,71 | 3.336 |
| Q4_K_M | *mainline* | 83,4 | 9,50 | 4.210 |

Todas as 6 execuções de texto por configuração obtiveram `ok`. O `ik` foi ~4% mais rápido que o *mainline* em `Q4_K_M` e usou **23% menos RAM**.

### 2. Modo *thinking* (`Q4_K_M`, `ik`)

Terceiro modelo da bancada a concluir o modo *thinking* com resposta final:

- **Tokens gerados:** 339 tokens (`finish_reason=stop`);
- **Saída:** 1.124 caracteres de raciocínio em inglês + resposta final de 281 caracteres em 2 frases corretas sobre adubação verde;
- **Tempo de parede:** **33,4 s** (contra ~5,7 s do modo *non-thinking* em `curta_factual`).

### 3. Visão (`Q4_K_M` + `mmproj-F16`)

| Engine | Leitura do prompt (tok/s) | Geração (tok/s) | Tempo total (s) | Tokens | Finalização | Termos OCR | RSS pico (MiB) |
|---|---:|---:|---:|---:|---|---|---:|
| **`ik`** | **26,1** | **9,88** | **62,3** | 500 | `length` | **8/8** | **3.947** |
| *mainline* | 20,9 | 8,81 | 76,4 | 500 | `length` | **8/8** | 5.434 |

Ambas as engines transcreveram **"Milheto"** corretamente (8/8 termos) em **62–76 s** — cerca de 3× mais rápido que o `Qwen3.5-4B` (185–236 s) — embora tenham truncado no limite de 500 tokens (`length`).

### 4. Qualidade textual observada

- **Instrução de 2 frases:** 100% de aderência.
- **JSON estrito:** 100% válido, 3 itens, chaves corretas, sem cercas Markdown e com práticas corretas (*"Rotação de culturas"*, *"Uso de adubação verde"*, *"Consórcio de culturas"*, *"Plantio consorciado"*).
- **Explicação técnica:** mais concisa que a dos Qwen (`finish=stop`), cobrindo 3/6 termos esperados na triagem.

---

## O que explica esses resultados

- **Arquitetura E2B (PLE):** embora o arquivo carregue 4,65B parâmetros totais (elevando o RSS para ~3,1–3,3 GiB), apenas ~2,3B são ativos por camada na geração, permitindo atingir ~10–11 tok/s em DDR3 sem sacrificar a qualidade visual do encoder.
- **Prefill visual rápido no `ik`:** a leitura do prompt de visão atingiu 26,1 tok/s no `ik` (contra 6,9 tok/s no `Qwen3.5-4B`), reduzindo drasticamente a latência por imagem.

---

## Limitações do experimento

- **Carga e repetições:** *load average* de 4,00 → 3,76 com picos intermediários, sem *crosscheck* em janela isolada; 2 repetições em texto e 1 em visão/*thinking*.
- **Truncamento em visão:** 500 tokens nas duas engines.
- **Áudio não testado** (ausência de prompt de áudio na bateria) e contexto limitado a 8.192 tokens (nativo 131.072).
- **Sem GPU:** *fine-tuning* não testado nesta máquina.

---

## Conclusão e decisão prática

O `Gemma 4 E2B it` apresentou o **melhor equilíbrio geral** da bancada até o momento: velocidade interativa (~10–11 tok/s), OCR de 8/8 termos em ~1 minuto, JSON limpo e *thinking* funcional em ~33 s.

**Diretrizes adotadas no laboratório:**

- **Configuração recomendada (texto):** `IQ4_XS` no `ik-llama-server` (`-c 8192 -t 3 -tb 4 -rtr --cache-ram 0`) — **10,88 tok/s** e **~3,15 GiB de RSS**.
- **Visão:** `ik` com `mmproj-F16` (62,3 s, OCR 8/8, aumentando `max_tokens` acima de 500 se precisar da explicação completa).
- **Thinking:** utilizável quando necessário (~33 s).

---

## Referências e arquivos associados

- Modelo base: `unsloth/gemma-4-E2B-it-GGUF` (licença Apache-2.0).
- Engines: `ik_llama.cpp` (commit `c9643ae`) e `llama.cpp` *mainline* (build `12818`, commit `a38695013`).
- Registro técnico interno completo: `pesquisas/laboratorio/2026-12-01-bench-gemma4-e2b-i5-4590-avx2.md` (não incluído no site estático).

---

## Histórico de versões

| Versão | Data | Descrição |
|---|---|---|
| 1.0 | 01/12/2026 | Versão inicial formatada para publicação editorial a partir do relatório experimental de laboratório. |
