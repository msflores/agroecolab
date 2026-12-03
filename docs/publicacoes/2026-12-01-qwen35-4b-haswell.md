# Testando `Qwen3.5-4B` (texto e visão) em CPU Haswell (AVX2)

**Resumo:** Avaliamos o modelo multimodal `Qwen3.5-4B` (`unsloth/Qwen3.5-4B-GGUF`, 4,206 bilhões de parâmetros) em CPU Intel Core i5-4590 (Haswell, AVX2) e 16 GB de RAM DDR3. Em `Q4_K_M` no `ik_llama.cpp` (`-t 3 -tb 4 -rtr`), o modelo atingiu **5,34 tokens/s** de geração e **3.083 MiB** de RSS (+13% de velocidade e −30% de RAM frente ao *mainline*). Foi o primeiro modelo da família a transcrever corretamente **"Milheto + Crotalária"** no teste de visão (8/8 termos, porém com tempo de 185–236 s e truncamento em 500 tokens) e a eliminar neologismos no conteúdo do JSON. Em contrapartida, `IQ4_XS` e `Q4_K_M` *mainline* falharam na sintaxe JSON por omitir a chave `}` final, e o modo *thinking* permaneceu inutilizável (259,9 s sem resposta).

| Metadado | Valor |
|---|---|
| **Data** | 01/12/2026 *(execução entre 30/11 e 01/12/2026)* |
| **Versão** | 1.0 |
| **Responsável editorial** | AgroEcoLab (pesquisa independente) |
| **Estado editorial** | Publicado |
| **Classificação** | Experimental |
| **Área de pesquisa** | Modelos compactos e inferência em hardware limitado |

---

## Por que fizemos este teste

Com o `0.8B` (~24 tok/s) e o `2B` (~10,4 tok/s) já medidos, avaliamos o degrau de **4B** para verificar se o ganho de capacidade eliminaria as invenções semânticas no JSON e corrigiria o erro persistente de OCR ("Milheto" → "Milho"), observando também se a velocidade em CPU Haswell ainda permaneceria utilizável para texto.

---

## Ambiente e o que foi testado

| Componente | Especificação |
|---|---|
| **Hardware** | Intel Core i5-4590 @ 3,30 GHz (turbo 3,70 GHz, 4 núcleos / 4 threads, AVX2 + FMA + F16C + BMI2, **sem AVX-512**), 16 GB RAM DDR3, sem GPU |
| **Sistema** | Ubuntu 26.04.1 LTS (Xubuntu), kernel `7.0.0-44-generic` |
| **Engine A** | `ik-llama-server` versão `1` (commit `c9643ae`), build Release com `GGML_NATIVE=ON` (Haswell) |
| **Engine B** | `llama-server` *mainline* `1.1.0-dev` (build `12818`, commit `a38695013`), prebuilt multi-arch |
| **Modelo** | `unsloth/Qwen3.5-4B-GGUF` (arquitetura `qwen35`, 4,206 B parâmetros, 32 camadas, hidden 2.560, contexto nativo 262.144, licença Apache-2.0) |
| **Quantizações** | `IQ4_XS` (2,477 GB), `Q4_K_M` (2,741 GB), `UD-Q4_K_XL` (2,912 GB), `Q6_K` (3,526 GB) e `Q8_0` (4,482 GB) |
| **Projetor de visão** | `mmproj-F16.gguf` (672,4 MB); áudio não suportado pelo modelo (N/A) |

---

## Como os testes foram conduzidos

- **Protocolo padrão:** bateria fixa (`curta_factual`, `explicacao_tecnica`, `json_estrito`, `visao_diagrama`), `temperature=0`, `seed=42`, `cache_prompt=false`, contexto 8.192, `-t 3 -tb 4`. Texto com 2 repetições (mediana); visão (`--no-mmproj-offload`) e *thinking* com 1 repetição.
- **Modo *thinking* por padrão:** diferentemente do 2B, o card do `Qwen3.5-4B` indica operação em *thinking* por padrão; validou-se no *smoke test* que `--thinking off` desativa corretamente o raciocínio (`reasoning_content=0`).
- **Interrupção e retomada:** um reinício do servidor interrompeu a bateria durante `Q6_K`; os 3 primeiros resultados (`Q4_K_M`, `UD-Q4_K_XL`, `IQ4_XS`) foram preservados e os 7 testes restantes foram retomados em segunda janela (`run_qwen35_4b_resume.sh`).

---

## Resultados

### 1. Quantizações no `ik-llama-server` (`-t 3 -tb 4 -rtr --cache-ram 0`)

| Quantização | Tam. (MB) | Leitura do prompt (tok/s) | Geração (tok/s) | RSS pico (MiB) | Startup (s) | JSON válido |
|---|---:|---:|---:|---:|---:|---|
| **Q4_K_M** | 2.740,9 | 20,9 | **5,34** | 3.083 | **26,2** | 2/2 |
| UD-Q4_K_XL | 2.912,1 | 17,4 | 4,09 | 3.246 | 36,8 | 2/2 |
| **IQ4_XS** | 2.477,1 | 18,0 | **5,42** | **2.831** | 43,8 | **0/2** |
| Q6_K | 3.526,0 | 18,6 | 3,51 | 3.831 | 40,6 | 2/2 |
| Q8_0 | 4.482,4 | 21,1 | 3,31 | 4.742 | 69,1 | 2/2 |

### 2. Comparativo de engines (`ik` vs. *mainline*)

| Engine | Quantização | Leitura do prompt (tok/s) | Geração (tok/s) | RSS pico (MiB) | Startup (s) |
|---|---|---:|---:|---:|---:|
| **`ik`** | Q4_K_M | **20,9** | **5,34** | **3.083** | **26,2** |
| *mainline* | Q4_K_M | 18,1 | 4,71 | 4.399 | 50,7 |
| **`ik`** | Q8_0 | **21,1** | **3,31** | 4.742 | **69,1** |
| *mainline* | Q8_0 | 14,8 | 2,92 | 4.761 | 97,4 |

O `ik` foi **+13% mais rápido** no *decode* em ambas as quantizações, usou **30% menos RSS** no `Q4_K_M` e iniciou cerca de **2× mais rápido**.

### 3. Modo *thinking* (`Q4_K_M`, `ik`)

Com orçamento de **1.200 tokens**, consumiu todo o limite em raciocínio em inglês (4.972 caracteres, `finish_reason=length`, **259,9 s** — 4,3 minutos) e entregou `content` vazio (0 caracteres).

### 4. Visão (`Q4_K_M` + `mmproj-F16`, 866 tokens de prompt)

| Engine | Leitura do prompt (tok/s) | Geração (tok/s) | Tempo total (s) | Tokens gerados | Finalização | RSS pico (MiB) | Termos OCR |
|---|---:|---:|---:|---:|---|---:|---|
| *mainline* | **11,08** | **4,67** | **185,0** | 500 | `length` | 5.314 | **8/8** |
| `ik` | 6,91 | 4,50 | 236,4 | 500 | `length` | **4.554** | **8/8** |

Ambas as engines transcreveram **"Milheto + Crotalária"** corretamente (8/8 termos), sendo o primeiro modelo da família a acertar o OCR completo. Contudo, ambas truncaram em 500 tokens (`length`) antes de concluir a explicação.

### 5. Avaliação qualitativa observada

- **Texto e precisão:** 100% de aderência às 2 frases na resposta curta e definições mais precisas de adubação verde (incorporação ao solo), sem erros conceituais graves.
- **JSON estrito:** o conteúdo semântico foi 100% coerente (*"Rotação de culturas"*, *"Plantio direto"*, *"Manejo integrado de pragas"*, *"Controle biológico"*), sem invenções. Porém, **4 de 14 execuções falharam sintaticamente** (`IQ4_XS` 2/2 e `Q4_K_M` *mainline* 2/2) por omitirem o `}` final de fechamento.

---

## O que explica esses resultados

- **Escala monotônica de custo e qualidade:** frente ao 2B, o 4B reduziu o *decode* novamente pela metade (~10,4 → 5,3 tok/s) e dobrou a RAM (~1,46 → 3,08 GiB), mas eliminou os neologismos conceituais e resolveu o OCR de "Milheto".
- **Startup sensível ao tamanho e cache:** carregar 2,7–4,5 GB de pesos em HDD/cache frio elevou o startup para 26–97 s.

---

## Limitações do experimento

- **Duas janelas de execução:** devido ao reinício do servidor no meio da matriz, as medições ocorreram sob cargas diferentes (*load* de 1,50 a 7,19) e sem *crosscheck* simultâneo entre engines.
- **Visão truncada:** o limite de 500 tokens cortou ambas as respostas de visão antes do fim.
- **Amostra pequena:** 2 repetições em texto e 1 em visão/*thinking*.

---

## Conclusão e decisão prática

O `Qwen3.5-4B` é o ponto em que a família atinge qualidade textual e de OCR confiável no conteúdo, mas a **~5,3 tok/s** de *decode* e **~3–4 min por imagem**, tornando a visão proibitiva para uso interativo e o *thinking* ainda inutilizável.

**Diretrizes adotadas no laboratório:**

- **Configuração padrão (texto):** `Q4_K_M` no `ik-llama-server` (`-c 8192 -t 3 -tb 4 -rtr --cache-ram 0`, `thinking` desligado) — ~5,34 tok/s, ~3,08 GiB de RSS e 100% de JSON válido.
- **Evitar `IQ4_XS` sem pós-processamento:** apesar da boa velocidade (5,42 tok/s), omitiu o `}` final em 2/2 testes de JSON.
- **Visão:** usar `max_tokens` entre 700 e 800 se for necessário evitar truncamento, apenas em tarefas assíncronas.

---

## Referências e arquivos associados

- Modelo base: `unsloth/Qwen3.5-4B-GGUF` (licença Apache-2.0).
- Engines: `ik_llama.cpp` (commit `c9643ae`) e `llama.cpp` *mainline* (build `12818`, commit `a38695013`).
- Registro técnico interno completo: `pesquisas/laboratorio/2026-12-01-bench-qwen3.5-4b-i5-4590-avx2.md` (não incluído no site estático).

---

## Histórico de versões

| Versão | Data | Descrição |
|---|---|---|
| 1.0 | 01/12/2026 | Versão inicial formatada para publicação editorial a partir do relatório experimental de laboratório. |
