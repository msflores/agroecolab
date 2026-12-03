# Testando `Ternary-Bonsai-2-9B` (`PQ2_0`) em CPU Haswell (AVX2)

**Resumo:** Avaliamos o modelo multimodal ternário `Ternary-Bonsai-2-9B` (`prism-ml/Ternary-Bonsai-2-9B-gguf`, ~8,95 bilhões de parâmetros em quantização `PQ2_0`) no `ik-llama-server` em CPU Intel Core i5-4590 (Haswell, AVX2) e 16 GB de RAM DDR3. Diferente do irmão de 27B (inviável a ~2 tok/s), o `Bonsai-2-9B` em `PQ2_0` entregou **5,87 tokens/s** na geração de texto com apenas **2.774 MiB** de RAM — velocidade equivalente ao `Qwen3.5-4B` com 10% menos memória. Foi também o segundo modelo da bancada a concluir o modo *thinking* com resposta final (518 tokens, `stop`, em **87,1 s**) e produziu JSON coerente (100% válido). Na visão, porém, custou **225,7 s** e voltou a errar "Milheto" → "Milho" (7/8 termos).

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

O primeiro experimento do laboratório descartou o `Ternary-Bonsai-2-27B` para uso interativo em Haswell (~2 tok/s em `PTQ1_0` no `openset-llm` e `ik_llama.cpp`). Testamos o `Ternary-Bonsai-2-9B` no formato `PQ2_0` — suportado nativamente pelo `ik-llama-server`, sem necessidade de engine customizada — para verificar se um modelo ternário de 9B alcançaria velocidade utilizável com baixo consumo de RAM.

---

## Ambiente e o que foi testado

| Componente | Especificação |
|---|---|
| **Hardware** | Intel Core i5-4590 @ 3,30 GHz (4 núcleos AVX2 / FMA / F16C, **sem AVX-512**), 16 GB RAM DDR3, sem GPU |
| **Engine** | `ik-llama-server` versão `1` (commit `c9643ae`), `-t 3 -tb 4 -rtr --cache-ram 0`, `--jinja` |
| **Modelo** | `prism-ml/Ternary-Bonsai-2-9B-gguf` (~8,95 B parâmetros, 32 camadas, hidden 4.096, contexto nativo 262.144, licença Apache-2.0) |
| **Peso testado** | `Ternary-Bonsai-2-9B-PQ2_0.gguf` (2,42 GB / 2,24 GiB, 2,15 bpw, ternário $\{-1, 0, +1\}$ com escalas F16) |
| **Projetor de visão** | `Ternary-Bonsai-2-9B-mmproj-Q8_0.gguf` (0,62 GB, recomendado pelo README para evitar falhas do BF16); áudio = N/A |

Ambos os arquivos tiveram SHA-256 verificados antes da execução.

---

## Como os testes foram conduzidos

Bateria padrão completa (`curta_factual`, `explicacao_tecnica`, `json_estrito` com 2 repetições + `visao_diagrama` e `thinking` em `curta_factual` com orçamento de 1.200 tokens, 1 repetição cada), `temperature=0`, `seed=42`, contexto 8.192. O *load average* variou de 2,22 a 5,40 (pós-matriz) com picos intermediários até 6,85.

---

## Resultados

### 1. Texto, visão e *thinking* (`PQ2_0` no `ik-llama-server`)

| Teste | Geração (tok/s) | Leitura do prompt (tok/s) | Tempo total | RSS pico (MiB) | Resultado |
|---|---:|---:|---:|---:|---|
| Texto (3 prompts) | **5,87** | 21,4 | ~22 s/prompt | **2.774** | 6/6 `ok` |
| Visão | 6,04 | 6,06 | **225,7 s** | 4.253 | 7/8 termos, `length` |
| Thinking (1.200) | 6,03 | 22,2 | **87,1 s** | 2.768 | `ok`, resposta final |

*Decode* por prompt de texto: `curta_factual` 5,52 tok/s · `explicacao_tecnica` 6,04 tok/s · `json_estrito` 5,87 tok/s.

### 2. Modo *thinking*

Segundo modelo da bancada (após o `SmolLM3-3B`) a concluir o raciocínio e entregar resposta final:

- **Tokens gerados:** 518 tokens (`finish_reason=stop`);
- **Saída:** 1.817 caracteres de raciocínio em inglês + resposta final de 204 caracteres em 2 frases em português sobre adubação verde;
- **Tempo de parede:** 87,1 s contra ~17 s no modo *non-thinking* (~5×).

### 3. Visão e qualidade textual

- **Visão (OCR):** 7/8 termos esperados; voltou a ler **"Milho"** em vez de **"Milheto"**, apresentou erro de grafia (*"microbíos"*) e truncou em 500 tokens (`length`) em 225,7 s.
- **Texto e JSON:** 100% de aderência às 2 frases; definição adequada de adubação verde; JSON 100% válido com termos coerentes (*"Policultura"*, *"Manejo Integrado de Pragas Naturais"*, *"Cobertura do Solo"*), sem neologismos absurdos.

---

## O que explica esses resultados

- **Compactação `PQ2_0` na DDR3:** com ~2,24 GiB de pesos para 8,95B parâmetros, o modelo cabe confortavelmente na RAM com 2,77 GiB de RSS e reduz o tráfego de memória por token ao mesmo patamar de um modelo denso de ~4B em 4 bits (`Qwen3.5-4B`: 5,34 tok/s e 3.083 MiB).
- **Custo do projetor de visão:** o prefill visual caiu para 6,06 tok/s, elevando o tempo por imagem para quase 4 minutos.

---

## Limitações do experimento

- **Configuração única:** avaliado apenas em `PQ2_0` no `ik-llama-server` (sem testar `Q2_0` no *mainline* nem `PTQ1_0` no `openset-llm`).
- **Carga variável:** *load* entre 2,2 e 6,85, sem *crosscheck* controlado.
- **Thinking restrito a 1 prompt** (`curta_factual`) e visão truncada em 500 tokens.

---

## Conclusão e decisão prática

O `Ternary-Bonsai-2-9B` em `PQ2_0` é o **único modelo ternário viável** testado nesta máquina Haswell, entregando ~5,9 tok/s, baixo consumo de RAM (~2,7 GiB), JSON coerente e *thinking* funcional (87 s).

**Diretrizes adotadas no laboratório:**

- **Uso recomendado (texto):** `PQ2_0` no `ik-llama-server` (`-c 8192 -t 3 -tb 4 -rtr --cache-ram 0`) quando se busca um modelo de ~9B leve em RAM para texto e JSON.
- **Visão:** não recomendada (226 s por imagem, truncamento e erro em "Milheto").

---

## Referências e arquivos associados

- Modelo base: `prism-ml/Ternary-Bonsai-2-9B-gguf` (licença Apache-2.0).
- Engine: `ik_llama.cpp` (commit `c9643ae`).
- Registro técnico interno completo: `pesquisas/laboratorio/2026-12-01-bench-bonsai-2-9b-i5-4590-avx2.md` (não incluído no site estático).

---

## Histórico de versões

| Versão | Data | Descrição |
|---|---|---|
| 1.0 | 01/12/2026 | Versão inicial formatada para publicação editorial a partir do relatório experimental de laboratório. |
