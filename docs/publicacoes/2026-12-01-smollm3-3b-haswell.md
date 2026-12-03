# Testando `SmolLM3-3B` (texto e *thinking dual-mode*) em CPU Haswell (AVX2)

**Resumo:** Avaliamos o modelo textual `SmolLM3-3B` (`unsloth/SmolLM3-3B-GGUF`, 3,075 bilhões de parâmetros) em CPU Intel Core i5-4590 (Haswell, AVX2) e 16 GB de RAM DDR3. Foi o primeiro modelo fora da família Qwen3.5 na bancada e o **primeiro a concluir o modo *thinking* com resposta final** (367 tokens, `stop`, em 63,0 s). Em velocidade, atingiu **7,63 tokens/s** em `IQ4_XS` no `ik_llama.cpp` (2.336 MiB de RSS) e **9,21 tokens/s** em `Q4_K_M` no *mainline* (3.783 MiB de RSS). Apesar de boa aderência a duas frases (100%) e JSON estável, apresentou um erro conceitual recorrente ao chamar plantas de cobertura de "ervas daninhas" no modo *non-thinking* (corrigido quando o *thinking* foi ativado) e não possui suporte a visão.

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

Após avaliar a família Qwen3.5 de 0,8B a 4B, testamos o `SmolLM3-3B` para verificar três hipóteses: se sua velocidade ficaria entre o Qwen3.5-2B (10,36 tok/s) e o 4B (5,34 tok/s), se o suporte declarado a português melhoraria a aderência em pt-BR e se seu modo *dual-mode reasoning* (`think` / `no_think`) resolveria a falha de encerramento de raciocínio observada nos Qwen menores.

---

## Ambiente e o que foi testado

| Componente | Especificação |
|---|---|
| **Hardware** | Intel Core i5-4590 @ 3,30 GHz (turbo 3,70 GHz, 4 núcleos / 4 threads, AVX2 + FMA + F16C + BMI2, **sem AVX-512**), 16 GB RAM DDR3, sem GPU |
| **Sistema** | Ubuntu 26.04.1 LTS (Xubuntu), kernel `7.0.0-44-generic` |
| **Engine A** | `ik-llama-server` versão `1` (commit `c9643ae`), build Release com `GGML_NATIVE=ON` (Haswell) |
| **Engine B** | `llama-server` *mainline* `1.1.0-dev` (build `12818`, commit `a38695013`), prebuilt multi-arch |
| **Modelo** | `unsloth/SmolLM3-3B-GGUF` (3,075 B parâmetros, 36 camadas, hidden 2.048, GQA + NoPE 3:1, contexto nativo 65.536 / YaRN 131.072, licença Apache-2.0) |
| **Quantizações** | `IQ4_XS` (1,72 GB), `Q4_K_M` (1,92 GB), `UD-Q4_K_XL` (1,94 GB), `Q6_K` (2,53 GB) e `Q8_0` (3,28 GB) |
| **Modalidades** | **Apenas texto** (sem `mmproj`; visão e áudio = N/A) |

---

## Como os testes foram conduzidos

- **Bateria textual:** prompts `curta_factual`, `explicacao_tecnica` e `json_estrito` (visão omitida por ser modelo *text-only*), `temperature=0`, `seed=42`, `cache_prompt=false`, contexto 8.192, `-t 3 -tb 4`, 2 repetições (mediana).
- **Thinking:** `curta_factual` com 1 repetição e orçamento de 1.200 tokens (`--thinking-max-tokens 1200`).
- **Fine-tuning:** não executado (exige GPU; apenas inferência foi medida).

---

## Resultados

### 1. Quantizações no `ik-llama-server` (`-t 3 -tb 4 -rtr --cache-ram 0`)

| Quantização | Tam. (MB) | Leitura do prompt (tok/s) | Geração (tok/s) | RSS pico (MiB) | Startup (s) | JSON válido |
|---|---:|---:|---:|---:|---:|---|
| **IQ4_XS** | 1.723,8 | 28,3 | **7,63** | **2.336** | 19,7 | 2/2 |
| Q4_K_M | 1.915,3 | 25,8 | 7,02 | 2.520 | 1,9–32,8* | 2/2 |
| UD-Q4_K_XL | 1.940,4 | 23,5 | 7,22 | 2.543 | 14,0 | 2/2 |
| Q6_K | 2.530,9 | 23,4 | 5,14 | 3.106 | 32,9 | 2/2 |
| Q8_0 | 3.275,6 | **45,7** | 6,08 | 3.815 | 43,0 | 2/2 |

*\*1,9 s com arquivos em cache do smoke test; 32,8 s com cache frio.*

### 2. Comparativo de engines (`ik` vs. *mainline*)

| Engine | Quantização | Leitura do prompt (tok/s) | Geração (tok/s) | RSS pico (MiB) | Startup (s) |
|---|---|---:|---:|---:|---:|
| `ik` | Q4_K_M | 25,8 | 7,02 | **2.520** | 1,9* |
| ***mainline*** | Q4_K_M | 35,5 | **9,21** | 3.783 | 31,1 |
| **`ik`** | Q8_0 | **45,7** | **6,08** | 3.815 | 43,0 |
| *mainline* | Q8_0 | 24,7 | 5,22 | 3.811 | 38,2 |

Em `Q4_K_M`, o *mainline* foi **31% mais rápido** no *decode* (9,21 vs. 7,02 tok/s), mas usou **50% mais RAM** (3.783 vs. 2.520 MiB). Em `Q8_0`, o `ik` venceu por 16%.

### 3. Modo *thinking dual-mode* (`Q4_K_M`, `ik`)

| Modo | Tokens gerados | Resposta (chars) | Raciocínio (chars) | Finalização | Geração (tok/s) | Tempo total (s) |
|---|---:|---:|---:|---|---:|---:|
| *Non-thinking* | 86 | 305 | 0 | `stop` | ~7,5 | 15,4 |
| **Thinking (1.200)** | **367** | **302** | 1.212 | **`stop`** | 6,83 | **63,0** |

Foi o **primeiro resultado positivo de *thinking* da bancada**: raciocínio curto em inglês (~280 tokens, sem loop) seguido de resposta final correta em 2 frases em português, evitando o erro conceitual do modo *non-thinking*.

### 4. Avaliação qualitativa observada

- **Instrução de 2 frases:** 100% de aderência em todas as configurações.
- **Erro conceitual recorrente (*non-thinking*):** quase todas as respostas curtas chamaram plantas de cobertura de **"ervas daninhas"**. No `Q8_0` *mainline*, a explicação técnica afirmou que a cobertura morta é *"retirada do campo, deixando o solo exposto"* (o oposto do conceito).
- **JSON estrito:** 100% válido sintaticamente (14/14) e sem neologismos absurdos, porém `Q4_K_M` (`ik` e *mainline*) e `UD-Q4_K_XL` envolveram o JSON em cercas ```` ```json ```` (desobedecendo ao pedido de "sem markdown") e inseriram anglicismos (*"Intercropping"*, *"Agroforestry"*).

---

## O que explica esses resultados

- **Overhead de KV cache:** para um modelo de 3B, o *overhead* de RAM no `ik` (~690 MiB) é bem maior que os ~250 MiB do Qwen3.5-2B, devido ao KV cache de 8k ocupar **576 MiB** (contra 96 MiB no Qwen3.5-2B).
- **Inversão entre engines:** a vantagem do *mainline* em `Q4_K_M` e do `ik` em `Q8_0` mostra que não há uma engine universalmente superior; o ganho depende da arquitetura e do formato de quantização.
- **Treinamento *dual-mode*:** a separação explícita entre `think` e `no_think` permitiu encerrar o raciocínio em ~280 tokens (~4,1× o tempo do *non-thinking*), ao contrário dos Qwen pequenos.

---

## Limitações do experimento

- **Carga variável:** *load average* crescente entre 1,87 e 6,94, sem *crosscheck* em janela isolada.
- **Sem visão e sem áudio:** não participou do teste de OCR de diagrama.
- **Thinking em apenas 1 prompt:** testado só em `curta_factual`, não em tarefas longas.

---

## Conclusão e decisão prática

O `SmolLM3-3B` é uma opção viável para texto em CPU Haswell (7–9 tok/s) com o diferencial de um modo *thinking* funcional em ~63 s, mas exige revisão conceitual no modo *non-thinking* devido à confusão frequente com "ervas daninhas".

**Diretrizes adotadas no laboratório:**

- **Padrão econômico (RAM):** `IQ4_XS` no `ik-llama-server` (`-c 8192 -t 3 -tb 4 -rtr --cache-ram 0`) — **7,63 tok/s** e **2,34 GiB de RSS**.
- **Alternativa de maior velocidade:** `Q4_K_M` no *mainline* (**9,21 tok/s**, consumindo 3,78 GiB de RSS).
- **Thinking:** recomendável quando a precisão conceitual importar mais que a latência (~63 s).

---

## Referências e arquivos associados

- Modelo base: `unsloth/SmolLM3-3B-GGUF` / `HuggingFaceTB/SmolLM3-3B` (licença Apache-2.0).
- Engines: `ik_llama.cpp` (commit `c9643ae`) e `llama.cpp` *mainline* (build `12818`, commit `a38695013`).
- Registro técnico interno completo: `pesquisas/laboratorio/2026-12-01-bench-smollm3-3b-i5-4590-avx2.md` (não incluído no site estático).

---

## Histórico de versões

| Versão | Data | Descrição |
|---|---|---|
| 1.0 | 01/12/2026 | Versão inicial formatada para publicação editorial a partir do relatório experimental de laboratório. |
