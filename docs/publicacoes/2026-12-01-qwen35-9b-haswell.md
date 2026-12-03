# Testando `Qwen3.5-9B` (texto e visão) em CPU Haswell (AVX2)

**Resumo:** Avaliamos o modelo multimodal `Qwen3.5-9B` (`unsloth/Qwen3.5-9B-GGUF`, 8,954 bilhões de parâmetros) em CPU Intel Core i5-4590 (Haswell, AVX2) e 16 GB de RAM DDR3, fechando a escada da família Qwen3.5. Em `IQ4_XS` no `ik_llama.cpp`, atingiu **3,38 tokens/s** de geração e **5.399 MiB** de RSS (em `Q4_K_M`, 3,10 tokens/s e 5.887 MiB, sendo ~4% mais rápido e 31% mais econômico em RAM que o *mainline*). O `Qwen3.5-9B` entregou 100% de aderência às duas frases, JSON 100% válido e coerente, OCR 8/8 em visão e foi o **primeiro modelo da família a concluir o modo *thinking*** com resposta final (775 tokens, `stop`, em **191 s**).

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

Após medir `0.8B`, `2B` e `4B`, testamos o `Qwen3.5-9B` para mapear o limite superior viável da família em 16 GB de RAM DDR3 e verificar se a escala de ~9B finalmente resolveria a falha crônica do modo *thinking* observada nos três tamanhos menores.

---

## Ambiente e o que foi testado

| Componente | Especificação |
|---|---|
| **Hardware** | Intel Core i5-4590 @ 3,30 GHz (4 núcleos / 4 threads, AVX2 + FMA + F16C + BMI2, **sem AVX-512**), 16 GB RAM DDR3, sem GPU |
| **Sistema** | Ubuntu 26.04.1 LTS (Xubuntu) |
| **Engine A** | `ik-llama-server` versão `1` (commit `c9643ae`) |
| **Engine B** | `llama-server` *mainline* `1.1.0-dev` (build `12818`, commit `a38695013`) |
| **Modelo** | `unsloth/Qwen3.5-9B-GGUF` (8,954 B parâmetros, 32 camadas, hidden 4.096, contexto nativo 262.144, licença Apache-2.0) |
| **Quantizações** | `IQ4_XS` (5,17 GB), `Q4_K_M` (5,68 GB) e `UD-Q4_K_XL` (5,97 GB) |
| **Projetor de visão** | `mmproj-F16.gguf` (0,92 GB); todos os arquivos com SHA-256 verificados |

---

## Como os testes foram conduzidos

Mesmo protocolo da bancada (`prompts_agroeco.json`: `curta_factual`, `explicacao_tecnica`, `json_estrito` e `visao_diagrama`), com `temperature=0`, `seed=42`, `cache_prompt=false`, contexto 8.192 e `-t 3 -tb 4` (`-rtr --cache-ram 0` no `ik`).

---

## Resultados

### 1. Texto e comparativo de quantizações e engines

| Quantização | Engine | Leitura do prompt (tok/s) | Geração (tok/s) | RSS pico (MiB) |
|---|---|---:|---:|---:|
| **IQ4_XS** | `ik` | **12,0** | **3,38** | **5.399** |
| Q4_K_M | `ik` | 11,5 | 3,10 | 5.887 |
| UD-Q4_K_XL | `ik` | 11,3 | 2,94 | 6.159 |
| Q4_K_M | *mainline* | 11,8 | 2,97 | 8.516 |

Todas as execuções de texto obtiveram status `ok`. O `ik` foi ~4% mais rápido no *decode* em `Q4_K_M` e consumiu **31% menos RAM** que o *mainline* (5.887 vs. 8.516 MiB).

### 2. Visão (`Q4_K_M` + `mmproj-F16`)

| Engine | Tempo total (s) | Tokens gerados | Finalização | Termos OCR | RSS pico (MiB) |
|---|---:|---:|---|---|---:|
| ***mainline*** | **219,4** | 477 | **`stop`** | **8/8** | 9.741 |
| `ik` | 257,1 | 500 | `length` | **8/8** | **7.611** |

Ambas as engines transcreveram **"Milheto"** corretamente (8/8 termos). O *mainline* completou a resposta (`stop`), enquanto o `ik` truncou em 500 tokens (`length`) usando menos RAM.

### 3. Modo *thinking* — mudança de comportamento na família

Diferentemente de `0.8B`, `2B` e `4B` (que esgotaram 1.200 tokens sem resposta), o `Qwen3.5-9B` **concluiu o raciocínio e entregou resposta final**:

- **Tokens gerados:** 775 tokens (`finish_reason=stop`);
- **Saída:** 2.873 caracteres de raciocínio em inglês + resposta final de 270 caracteres em 2 frases corretas sobre adubação verde;
- **Tempo de parede:** **191 s** (~9× mais lento que os ~22 s no modo *non-thinking*).

### 4. Qualidade textual observada

- **Instrução de 2 frases:** 100% de aderência.
- **JSON estrito:** 100% válido na sintaxe e semanticamente correto.
- **Explicação técnica:** coerente e bem estruturada.

---

## O que explica esses resultados

- **Curva previsível na família:** entre 0,8B, 2B, 4B e 9B, cada dobra aproximada de parâmetros reduziu o *decode* à metade (~24,3 → 10,4 → 5,3 → 3,1 tok/s) e dobrou a RAM (~0,75 → 1,46 → 3,08 → 5,89 GiB) devido ao limite de banda da memória DDR3.
- **Limiar de raciocínio:** apenas ao atingir ~9B o modelo conseguiu encerrar a cadeia de *thinking* em inglês e emitir a resposta final em português dentro do orçamento de 1.200 tokens.

---

## Limitações do experimento

- **Latência elevada:** 3,1–3,4 tok/s em texto, ~3,7–4,3 min por imagem em visão e 191 s em *thinking* restringem o uso interativo.
- **Startup longo:** inicialização entre 64 e 93 s registrada na família nesta faixa de tamanho.
- **Escopo:** avaliado em contexto de 8.192 tokens, sem GPU e com amostra reduzida de repetições.

---

## Conclusão e decisão prática

O `Qwen3.5-9B` fecha a família com o melhor equilíbrio de qualidade e o único modo *thinking* funcional entre os quatro tamanhos, mas seu custo em CPU Haswell o direciona para **tarefas em lote ou assíncronas**, não para chat interativo.

**Diretrizes adotadas no laboratório:**

- **Configuração recomendada (texto):** `IQ4_XS` no `ik-llama-server` (`-c 8192 -t 3 -tb 4 -rtr --cache-ram 0`, `thinking` desligado) — **3,38 tok/s** e **~5,4 GiB de RSS**.
- **Visão:** preferir o *mainline* quando a completude da resposta importar (219,4 s, `stop`, porém ~9,7 GiB de RAM).
- **Thinking:** utilizável apenas em execuções assíncronas sem restrição de tempo (191 s).

---

## Referências e arquivos associados

- Modelo base: `unsloth/Qwen3.5-9B-GGUF` (licença Apache-2.0).
- Engines: `ik_llama.cpp` (commit `c9643ae`) e `llama.cpp` *mainline* (build `12818`, commit `a38695013`).
- Registro técnico interno completo: `pesquisas/laboratorio/2026-12-01-bench-qwen3.5-9b-i5-4590-avx2.md` (não incluído no site estático).

---

## Histórico de versões

| Versão | Data | Descrição |
|---|---|---|
| 1.0 | 01/12/2026 | Versão inicial formatada para publicação editorial a partir do relatório experimental de laboratório. |
