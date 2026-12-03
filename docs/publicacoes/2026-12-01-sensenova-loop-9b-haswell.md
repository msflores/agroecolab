# Testando `SenseNova-Loop-9B` (`Q4_K_M`, `ik-llama-server`) em CPU Haswell (AVX2)

**Resumo:** Avaliamos o modelo multimodal recorrente `SenseNova-Loop-9B` (`sensenova/SenseNova-Loop-9B-GGUF`, 9,2 bilhões de parâmetros, arquitetura `sensenova_loop`) em `Q4_K_M` no `ik-llama-server` em CPU Intel Core i5-4590 (Haswell, AVX2) e 16 GB de RAM DDR3. Confirmamos que o `ik-llama-server` (commit `c9643ae`) suporta a arquitetura nativamente sem build customizado. Na qualidade, entregou 100% de aderência às duas frases, JSON válido, OCR 8/8 em visão ("Milheto" correto) e *thinking* funcional em **86,6 s** (167 tokens, `stop`). Contudo, foi o modelo mais lento entre os ~9B: **1,90 tokens/s** em texto (~50 s por prompt, 6.178 MiB de RSS) e **467,8 s (~7,8 minutos)** por imagem em visão, tornando-o inadequado para uso interativo nesta máquina.

| Metadado | Valor |
|---|---|
| **Data** | 01/12/2026 |
| **Versão** | 1.0 |
| **Responsável editorial** | AgroEcoLab (pesquisa independente) |
| **Estado editorial** | Publicado |
| **Classificação** | Experimental (resultado negativo relevante para uso interativo) |
| **Área de pesquisa** | Modelos compactos e inferência em hardware limitado |

---

## Por que fizemos este teste

O `SenseNova-Loop-9B` emprega passadas recorrentes (*loops*) e *multi-token prediction* (MTP), exigindo suporte específico à arquitetura `sensenova_loop`. Avaliamos se o `ik-llama-server` já disponível no laboratório carregava o modelo sem compilação dedicada e qual seria o impacto dessas passadas recorrentes sobre velocidade e qualidade frente ao `Qwen3.5-9B` e ao `Gemma 4 E4B`.

---

## Ambiente e o que foi testado

| Componente | Especificação |
|---|---|
| **Hardware** | Intel Core i5-4590 @ 3,30 GHz (4 núcleos AVX2 / FMA / F16C, **sem AVX-512**), 16 GB RAM DDR3, sem GPU |
| **Engine** | `ik-llama-server` versão `1` (commit `c9643ae`), `-t 3 -tb 4 -rtr --cache-ram 0`, `--jinja` |
| **Modelo** | `sensenova/SenseNova-Loop-9B-GGUF` (9,2 B parâmetros, 32 camadas, hidden 4.096, contexto nativo 262.144, licença Apache-2.0) |
| **Arquivos** | `SenseNova-Loop-9B-Q4_K_M.gguf` (5,82 GB, 5,05 bpw) + `mmproj-F16.gguf` (0,92 GB), SHA-256 verificados |

---

## Como os testes foram conduzidos

Bateria padrão completa (`curta_factual`, `explicacao_tecnica`, `json_estrito` com 2 repetições + `visao_diagrama` e `thinking` em `curta_factual` com 1.200 tokens, 1 repetição cada), `temperature=0`, `seed=42`, contexto 8.192.

---

## Resultados

### 1. Texto, visão e *thinking* (`Q4_K_M` no `ik-llama-server`)

| Teste | Geração (tok/s) | Leitura do prompt (tok/s) | Tempo total | RSS pico (MiB) | Resultado |
|---|---:|---:|---:|---:|---|
| Texto (3 prompts) | **1,90** | 6,28 | ~50 s/prompt | 6.178 | 6/6 `ok` |
| Visão | 1,87 | 4,32 | **467,8 s** | 7.917 | 8/8 termos, `length` |
| Thinking (1.200) | 1,99 | 9,32 | **86,6 s** | 6.081 | `ok`, resposta final |

### 2. Qualidade, visão e *thinking*

- **Thinking econômico:** gerou apenas 167 tokens (`finish_reason=stop`, 314 caracteres de raciocínio e resposta final de 433 caracteres em 2 frases), concluindo em **86,6 s** — mais rápido no relógio que o `Qwen3.5-9B` (191 s) apesar do *decode* menor, por ser muito mais conciso.
- **Visão:** OCR completo (8/8 termos, incluindo "Milheto"), porém truncado em 500 tokens (`length`) ao custo de **7,8 minutos** por imagem.
- **Texto e JSON:** 100% de aderência às 2 frases, JSON válido e explicação técnica coerente.

---

## O que explica esses resultados

- **Custo da recorrência (*loops*) e MTP:** apesar de ter praticamente o mesmo número de parâmetros que o `Qwen3.5-9B` (9,2B vs. 8,95B), o `SenseNova-Loop-9B` foi **~40% mais lento** (1,90 vs. 3,10 tok/s em `Q4_K_M`), refletindo o trabalho computacional adicional das múltiplas passadas recorrentes por token.

---

## Limitações do experimento

- **Quantização e engine únicas:** avaliado apenas em `Q4_K_M` no `ik-llama-server`.
- **Visão truncada** em 500 tokens e contexto restrito a 8.192 tokens.

---

## Conclusão e decisão prática

Embora o suporte nativo no `ik-llama-server` funcione e a qualidade das respostas (incluindo *thinking* conciso e OCR 8/8) seja sólida, a velocidade de **1,90 tok/s** em texto e **~7,8 min por imagem** torna o `SenseNova-Loop-9B` **não recomendado para uso interativo** em CPU Haswell. Para faixa de ~9B nesta máquina, o `Qwen3.5-9B` (3,10–3,38 tok/s) ou o `Ternary-Bonsai-2-9B` em `PQ2_0` (5,87 tok/s) oferecem melhor relação custo-tempo.

---

## Referências e arquivos associados

- Modelo base: `sensenova/SenseNova-Loop-9B-GGUF` (licença Apache-2.0).
- Engine: `ik_llama.cpp` (commit `c9643ae`).
- Registro técnico interno completo: `pesquisas/laboratorio/2026-12-01-bench-sensenova-loop-9b-i5-4590-avx2.md` (não incluído no site estático).

---

## Histórico de versões

| Versão | Data | Descrição |
|---|---|---|
| 1.0 | 01/12/2026 | Versão inicial formatada para publicação editorial a partir do relatório experimental de laboratório. |
