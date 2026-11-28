# RELATÓRIO — ESTUDO 05: COLISÃO DE TÍTULO NO REGISTRO DE PRESENÇA DE MESÁRIO

**Escopo: 2º turno de 2026, 25/10/2026.**

**Data de corte:** catálogo de seções gerado em 25/10/2026 às 23:22:31; arquivos de log do pleito 3221 baixados em 25/11/2026 (hash de cada arquivo registrado em `data/censo/logs_2026_t2_s*.csv`; cache dos originais conferido por SHA-256, 0 divergentes em 149.462 arquivos).

**Aviso obrigatório.** Não ter repetição de número de título não inocenta as demais seções do país. A busca por seções atípicas sem colisão é a pergunta do Estudo 03 (mesário pianista), com protocolo próprio.

**Poder.** Com a expectativa central de 22,4 colisões (IC 95% do nulo: 10 a 36), o corte unilateral de 5% é 31 eventos, e o poder para detectar razão 2 é de 98,8%. A afirmação da emenda 04 de que o poder ficaria abaixo de 80% valia para a expectativa estimada na época (cerca de 7) e não vale mais.

## RESUMO

O estudo mede, nos logs das urnas do 2º turno de 2026, se o mesmo título aparece no registro de presença de mesário em seções diferentes mais vezes do que um modelo de erro de digitação explica. O censo cobriu 499.178 seções (3.799.442 registros). Foram observadas 5.092 colisões. A taxa de erro de digitação medida é de 10,3% por registro, dominada pela omissão de um dígito. O nulo prevê 22,4 colisões (IC 95%: 10 a 36). O observado é 4.875 na faixa de menos de 1 km, 195 entre 1 e 50 km e 19 acima de 50 km; só a última cabe no nulo. A validação do modelo pelos bloqueios foi reprovada (61 casos contra 0,2 esperado), de modo que o modelo não pode ser usado para afirmar que o volume é acidente. Seções com colisão não diferem das vizinhas em métricas de habilitação, abstenção e movimento de votos. O estudo não conclui fraude.

**Palavras-chave:** título de eleitor; registro de mesário; erro de digitação; logs de urna; eleições 2026.

## 1 VEREDITOS

| Veredito | Resultado |
|---|---|
| **Mecanismo** | **O modelo de erro de digitação foi rejeitado na validação pela classe 2** (61 observados, 0,22 esperado, faixa de aceitação 0 a 2). Ele não pode ser usado para dizer "é acidente". |
| **Magnitude, faixa A (menos de 1 km)** | O observado (4.875) excede o máximo explicável por este mecanismo (4) em 1.219 vezes. Piso, porque o modelo foi rejeitado. |
| **Magnitude, faixa B (1 a 50 km)** | O observado (195) excede o máximo explicável (12) em 16 vezes. Piso. |
| **Magnitude, faixa C (mais de 50 km)** | O observado total (19) corresponde a 0,66 do máximo explicável (29). Razão O/E 1,15, IC 95% 0,69 a 1,80. Por período e por intervalo há células acima do limite (seções 6 e 7). |
| **Local** | 365 das 6.101 seções com colisão (G1) são anômalas no painel; 5.736 (G2) são normais. A proporção anômala (5,9%) é igual ou menor que a das vizinhas sem colisão (6,5%). |
| **Concentração** | Achado de concentração declarado (seção 8). |
| **Faixa A** | Veredito próprio na seção 9. |
| **Caso nominal** | Porto Seguro–Casa Nova: faixa C, rótulo "não classificado entre F0 e F5" (seção 10). |

**Conclusão em uma linha.** Mecanismo: o modelo de erro de digitação não passou na validação pela classe 2 e não pode afirmar acidente; magnitude: o observado excede o máximo explicável em 1.219 vezes na faixa A e 16 vezes na faixa B (pisos), e corresponde a 0,66 do máximo na faixa C.

## 2 DADOS E DENOMINADOR

Reconciliação completa em `registro/reconciliacao_N_2t2026.md`.

| Item | Seções |
|---|---|
| Catalogadas no 2º turno | 517.179 |
| Agregadas, sem urna nem arquivo próprio | 17.931 |
| Principais | 499.248 |
| Principais com log lido (1 por seção) | **499.178** |
| Exterior sem log (41 não instaladas, 29 sem arquivo) | 70 |
| Com log e sem registro de mesário no dia | 147 |
| Logs com relógio inconsistente (excluídos) | 8 |

N (registros de presença) = **3.799.442**; títulos únicos = 1.987.827. O exterior entra no numerador e no denominador, com linha própria (38 colisões, esperadas 0,04).

Fase 0 do 2º turno: `registro/fase0_2t_vocabulario.md`. A ordem do dia é zerésima, registro de mesários, urna pronta. Os arquivos de log carregam linhas de 04/10; o filtro pela data 25/10/2026 as descarta.

## 3 TAXA DE ERRO DE DIGITAÇÃO (p1)

Estimador: pares de títulos na mesma seção a um erro de distância, do tipo **erro aceito** (um dos dois aparece uma única vez e os ciclos em que cada um aparece são disjuntos). 3.793 pares de quase-duplicados, dos quais 3.570 usados em p1 após o leave-one-out.

| Caminho | Quase-duplicados | p2 (aprovação no DV) | p1 |
|---|---|---|---|
| Omissão | 2.985 | — | 9,30% |
| Substituição no corpo | 481 | 1,89% | 0,78% |
| Substituição no prefixo de UF | 18 | 0,76% | 0,077% |
| Transposição adjacente | 53 | 1,25% | 0,14% |
| Erro gêmeo | 29 | 10,3% | 0,008% |
| Transposição com salto | 4 | 1,31% | 0,010% |
| Substituição no DV | 0 | 0% (não gera número válido) | não mensurável |
| **Total** | — | p2 ponderado 1,00% | **10,30% (IC 95%: 9,97% a 10,65%)** |

- Probabilidade de visibilidade d = 0,910.
- Taxa de rejeição de título inválido: 11,8% das tentativas.
- **A omissão responde por 90% dos erros.** Num controle de mesmo local, a taxa de pares de omissão é cerca de 2.000 vezes maior dentro da mesma seção do que entre seções do mesmo local (emenda 07). A variante dominante é o zero à esquerda.
- A aprovação medida para erro no prefixo de UF é 0,76%, e não 28/100.
- 67,7% dos registros vêm marcados "não é eleitor da seção" e são aceitos.

## 4 DENSIDADE LOCAL (D) E NULO

D = 3,02 × 10⁻⁵ por erro. D intra-seção = 5,7 × 10⁻⁷. Leave-one-out: 4.811 títulos em colisão e 7.149 títulos de erro aceito fora de D (19.499 registros); 9 pares de erro aceito excluídos de p1. A etapa de parâmetros teve acesso ao censo completo.

D por UF (tabela completa em `D_por_uf.csv`; por zona em `D_por_zona.csv`, 2.641 zonas):

| UF | D | UF | D |
|---|---|---|---|
| SE | 7,9 × 10⁻⁵ | TO | 1,8 × 10⁻⁵ |
| GO | 5,1 × 10⁻⁵ | RR | 1,8 × 10⁻⁵ |
| MA | 4,5 × 10⁻⁵ | AL | 2,0 × 10⁻⁵ |
| DF | 4,1 × 10⁻⁵ | AC | 2,1 × 10⁻⁵ |

Colisões esperadas:

| Via | Esperado |
|---|---|
| Via 1: N × p1 × D | 11,8 |
| Via 2 (10.000 réplicas, central) | 22,4 (IC 95%: 10 a 36) |
| Via 2, p1 × 0,5 | 11,2 (3 a 21) |
| Via 2, D × 1,5 | 33,3 (18 a 50) |
| Via 2, p1 × 2 | 44,8 (28 a 64) |
| Via 3 (dois erros no mesmo título, segunda ordem) | 0,12 |

A Via 1 diverge da Via 2 em 47%, abaixo do limite de 50% para investigação obrigatória. A previsão do mecanismo de que a contagem cresce com a densidade de títulos da UF **não se sustenta**: correlação de Spearman entre D por UF e colisões por registro = 0,04 (p = 0,83).

## 5 VALIDAÇÃO CRUZADA (SOMENTE CLASSE 2)

| Classe de bloqueio | Bloqueios |
|---|---|
| 1 pós-reinício | 4.192 |
| **2 erro de digitação para outro mesário da seção (numerador da validação)** | **61** |
| 3 redigitação imediata | 35.697 |
| 4 redigitação em ciclo posterior (resíduo descrito; fora da razão) | 148.920 |
| Total | 188.870 |

- Classe 2: 61 observados contra 0,22 esperado (faixa de aceitação 0 a 2). **Validação reprovada.**
- Sensibilidade da janela de reinício: classe 2 com 15, 30 e 60 minutos = 62, 61 e 61. Não é estável (variação de 1 caso). A condição pré-registrada foi acionada; a janela não foi incorporada ao pré-registro antes do congelamento. Não muda o resultado da validação, que reprova nas três janelas.
- Razão classe 2 / colisão: prevista 0,010; observada 0,012.
- Classe 4: 143.867 no ciclo "durante a votação" (re-registro da mesa), 4.917 em "antes" e 136 em "após". Padrão "antes do primeiro voto, 15 a 60 min após o registro": 5.791.

**Diagnóstico posterior, não é revalidação.** Dos 61 bloqueios da classe 2, 42 ocorrem no ciclo "durante a votação" e a mediana do intervalo desde o registro original é de 9,4 horas; 21 envolvem pares de títulos vizinhos legítimos e 40 pares de erro aceito. Isso é compatível com mesário que redigita o próprio título mais tarde, e não com erro que cai no título de um colega no momento da digitação. A classe 2 como pré-registrada captura esse padrão e portanto não mede o que o modelo prevê. O veredito de mecanismo pré-registrado se mantém (modelo rejeitado); o diagnóstico serve para uma emenda futura, com a classe 2 limitada a bloqueios logo após a digitação.

## 6 COLISÕES POR FAIXA

N = 5.092 (nenhuma excluída por mesma urna, linha idêntica ou relógio). Esperado e limite superior do nulo, observado e razão:

| Faixa | Observado | Esperado | IC 95% do nulo | Razão O/E (IC 95%) |
|---|---|---|---|---|
| A (menos de 1 km) | 4.875 | 0,67 | 0 a 4 | 7.300 (7.097 a 7.508) |
| B (1 a 50 km) | 195 | 5,04 | 0 a 12 | 38,7 (33,4 a 44,5) |
| C (mais de 50 km) | 19 | 16,52 | 6 a 29 | 1,15 (0,69 a 1,80) |
| Sem coordenada | 3 | 0,21 | 0 a 2 | 14,1 (2,9 a 41,2) |

Tabela cruzada, distância × intervalo (observado / esperado; limite superior do nulo):

| Distância | Menos de 60 s | 1 a 30 min | 30 min a 4 h | Mais de 4 h |
|---|---|---|---|---|
| A | 125 / 0,08 (1) | 1.403 / 0,23 (1) | 716 / 0,02 (0) | 2.631 / 0,34 (2) |
| B | 9 / 0,48 (2) | 29 / 1,81 (5) | 69 / 0,23 (1) | 88 / 2,52 (6) |
| C | 3 / 1,50 (4) | 4 / 5,73 (11) | 6 / 1,02 (3) | 6 / 8,27 (14) |

Faixa C: o total cabe no nulo (19 contra limite 29) e a célula de menos de 60 s também (3 observadas, limite 4). **A célula de 30 min a 4 h excede o limite (6 contra 3)**, e as de 1 a 30 min (4 contra 11) e de mais de 4 h (6 contra 14) ficam abaixo. A composição por intervalo da faixa C difere do nulo, mesmo com o total compatível. A sensibilidade (p1 × 0,5, D × 1,5, p1 × 2) muda a conclusão do total da faixa C (frágil); as faixas A e B excedem o limite em todos os cenários.

Por UF: só SP tem expectativa acima de 3 (4,48), com 817 observadas (limite 11). Os estratos por eleitorado (G ≥ 10 milhões, M de 4 a 10 milhões, P abaixo de 4 milhões) têm 1.321, 1.851 e 1.103 observadas, contra 5,2, 8,0 e 4,7 esperadas. Esses números por UF somam todas as faixas e são dominados pela faixa A; não foram decompostos por faixa.

## 7 HISTOGRAMA DOS HORÁRIOS DE REGISTRO E ESTRATIFICAÇÃO

Registros de presença por hora (arquivo completo em 15 minutos: `horarios_registro.csv`):

| Hora | Primeiro registro da mesa | Posteriores | % do total |
|---|---|---|---|
| 5h | 2.703 | 6.935 | 0,3 |
| 6h | 28.021 | 76.753 | 2,8 |
| **7h** | 454.713 | 1.269.598 | **45,4** |
| 8h | 9.219 | 68.748 | 2,1 |
| 9h a 14h | 980 | 18.899 | 0,5 |
| 15h | 94 | 11.212 | 0,3 |
| 16h | 279 | 107.502 | 2,8 |
| **17h** | 2.965 | 1.713.849 | **45,2** |
| 18h a 20h | 49 | 26.923 | 0,7 |

49,6% dos registros ocorrem depois das 9h e 45,9% depois das 17h. O critério pré-registrado (mais de 5% após as 9h) obriga a estratificação por período, em `tabela_faixas_por_periodo.csv`. A distribuição é bimodal: o registro "antes da votação" concentra-se às 7h e o "após a votação" às 17h, o que reflete a prorrogação até as 19h. Por período, o observado excede o limite do nulo nas faixas A e B em todos os períodos. Na faixa C, o observado é 10 de manhã (esperado 4,3; limite 9), 4 à tarde (esperado 0,7; limite 3) e 5 depois das 17h (esperado 11,6; limite 21): **duas das três faixas de período ficam acima do limite por uma unidade, e a de depois das 17h fica abaixo do esperado**. O total da faixa C cabe no nulo porque o excesso de manhã e à tarde é compensado pelo déficit depois das 17h; a leitura pré-registrada é a do total, e o resultado estratificado é descrito aqui como achado adicional.

## 8 DISPERSÃO E CONCENTRAÇÃO

- Seções envolvidas: 6.101 (1,22% das seções com log); locais de votação envolvidos: 2.786 (2,9%).
- Máximo por seção: 9; máximo por local: 16. Em ambos P_sim = 0 (nenhuma réplica do nulo chega a esses valores).
- Índice de dispersão por seção: 3,30 (acima de 1).
- Qui-quadrado por UF: 1.082,6 com 27 graus de liberdade (p ≈ 10⁻²¹⁰).

**Achado de concentração declarado** (menos de 5% das seções e dos locais com P_sim < 0,05). Ele não é absorvido pelo veredito de volume. A leitura exige cautela: 4.761 das colisões estão no mesmo local de votação, e a concentração por local é esperada se o mesmo mesário aparece em seções do mesmo prédio.

## 9 FAIXA A (MENOS DE 1 KM): VEREDITO PRÓPRIO

Das 4.875 colisões da faixa A:
- **1.532** são `substituicao_compativel` (registro no ciclo "durante a votação", ou mesa de destino incompleta, e intervalo compatível com deslocamento a pé);
- **3.343** permanecem `nao_explicado`;
- **3** têm quase-duplicado na seção e **550** têm biometria não coincidente na ponta de digitação (classes de teste de caso).

Leitura de uma amostra de 300 casos do mesmo local, no log bruto:
- em 296 dos 300, as duas pontas têm mensagem de digitação do título;
- a mediana do intervalo é de 6,7 horas (mínimo de 4 minutos, no percentil 10);
- 129 envolvem registro "antes" numa seção e "após" na outra;
- em 93 (31%), o título é de eleitor da seção e a digital conferiu em uma das pontas;
- mediana de 6 mesários por seção e nenhum outro título compartilhado na mediana.

O padrão é de pessoa que aparece em duas seções do mesmo prédio ao longo do dia. A regra pré-registrada só aceita como explicação o ciclo "durante" ou a mesa incompleta, e por isso 68,6% da faixa A fica "não explicado". Isso é o que a regra mede. Não é, por si só, indício de irregularidade, e a base pública de convocados (agregada por zona, sem título nem seção) não permite verificar a designação.

## 10 TESTE DE CASO E FAMÍLIAS

Rótulos (`colisoes_caso.csv`): **5.083 "não classificado entre F0 e F5"** e 9 com quase-duplicado do tipo erro aceito (F0). Nenhum caso foi marcado F5 por falta de quase-duplicado.

**Separação agregada F0/F5.** Sob erro de digitação, 91% das colisões deveriam deixar um quase-duplicado do tipo erro aceito na seção. Observado: 9 de 5.092 (0,18%). Nas faixas B e C, onde o argumento não é afetado por mesário que se desloca dentro do prédio, 6 de 214 (2,8%; faixa B 1,0%, faixa C 21,1%). Binomial unilateral: p < 10⁻²⁰⁰. **O conjunto não tem a forma de erro de digitação.**

Famílias nas 214 colisões das faixas B e C:

| Família | Casos compatíveis |
|---|---|
| F0 erro de digitação | 214 (sempre compatível sem título pretendido conhecido) |
| F1 nulo mal especificado | 214 (a validação não foi aprovada, então não é eliminada) |
| F5 digitação intencional | 214 |
| F2 procedimento não documentado | 186 (28 eliminados por velocidade exigida acima de 120 km/h) |
| F4 carga ou mídia compartilhada | 110 (por 2 ou mais outros títulos repetidos juntos; **nenhum** por código de carga 1 ou urna efetivada) |
| F6 registro fictício | 15 (sinais: ponta sem mensagem de digitação, assinatura divergente, lacuna acima de 300 s ou seção G1) |
| F3 erro sistemático de software | 0 (digitação nas duas pontas em todos os 214, modelos ou versões diferentes em 19) |

- Em 110 das 214 colisões B/C, as duas seções repetem pelo menos dois outros títulos. Isso mostra equipes de mesários repetidas entre seções, mas esse discriminador não separa F4 de designação legítima de uma equipe (F2) com os dados disponíveis.
- Nenhuma colisão B/C tem código de carga 1 ou número de urna efetivada igual nas duas pontas.
- Classificação do teste de caso nas faixas B e C (214 casos): 61 com o dono conferido por biometria numa ponta (57 na faixa B e 4 na C), 22 com biometria não coincidente, 6 com quase-duplicado e 125 "resíduo sem explicação no log".

**Caso nominal: Porto Seguro (BA, zona 122, seção 643)–Casa Nova (BA, zona 66, seção 249).**
- Faixa C, 804,7 km, 21 s entre o registro de Porto Seguro ("após", 17:02:54) e o de Casa Nova ("após", 17:03:15).
- Em Porto Seguro o título é de eleitor da seção e a digital conferiu; em Casa Nova não é eleitor da seção e não houve conferência.
- Mensagem de digitação nas duas pontas. Modelos de urna diferentes (UE2020 e UE2022), mesma versão de software, assinaturas conferidas, sem lacuna, sem código de carga ou urna comum, sem outros títulos compartilhados.
- Rótulo: não classificado entre F0 e F5. Famílias eliminadas: F2, F3, F4, F6. Compatíveis: F0, F1, F5.
- A faixa C como um todo cabe no nulo (19 observadas, limite 29). Esse caso não é analisado com estatística diferente dos demais.

## 11 PAINEL LOCAL, TESTE CONJUNTO E VOTOS

Universo: 78.574 seções, errata E06-1 (`protocolos/08_errata_estudo05_universo_painel_20261126.md`); 111.133 seções com painel completo (6.101 com colisão, 105.032 de controle).

Taxa de outlier (|z| robusto > 3 em relação às vizinhas):

| Métrica | Seções com colisão | Controle |
|---|---|---|
| Variação da abstenção | 4,07% | 4,52% |
| Habilitação sem biometria | 5,34% | 5,02% |
| Habilitação por mesário | 6,33% | 6,03% |
| "Não é eleitor da seção" | 2,74% | 2,75% |
| Movimento de cada finalista | 5,93% | 7,91% |
| Liberação manual | 4,52% | 4,29% |
| Porta estreita | 3,43% | 2,50% |
| **Seção anômala (2 ou mais métricas)** | **5,93%** | **6,50%** |

**Teste conjunto** (permutação dos rótulos de colisão dentro de município × modelo de urna, 10.000 réplicas): 362 seções com colisão anômalas contra 420 esperadas (razão 0,86; p = 0,999). **A proporção anômala não excede a da permutação.** O cruzamento com os votos (`votos_outlier.csv`) dá 3,4% de outliers entre as 4.783 seções com vizinhas suficientes.

Leitura congelada: o cruzamento não confirma digitação nem prova manipulação. Ele indica apenas que as seções com colisão se comportam como as vizinhas. A família 6 não ganha indício independente. A porta estreita é um pouco mais frequente nas seções com colisão (3,4% contra 2,5%), e sozinha não classifica seção.

Limite do cruzamento: não vê alteração que tenha atingido os dois turnos por igual, nem alteração só no 2º turno que não deixe rastro relativo ao 1º.

## 12 SEÇÃO DE LIMITAÇÕES

1. **Comparação histórica não executada.** O censo do 2º turno de 2022 ficou parcial (cerca de 41% das seções) e foi pausado; sem ele não se pode dizer se 2026 fica dentro da faixa de um ano homologado. 2018 está indisponível no TSE (URLs, códigos HTTP e horários em `registro/verificacao_2018.md`; vigia diário ativo até a diplomação).
2. **Validação.** A classe 2 pré-registrada foi acionada por redigitação tardia do mesmo mesário (seção 5). O veredito de mecanismo pré-registrado se mantém, mas a validação não mede o que o modelo prevê.
3. **Faixa A.** A regra de substituição é conservadora e deixa 68,6% "não explicado". A designação legítima não é verificável: a base de convocados é agregada por zona, sem título nem seção.
4. **Identidade.** O título no log não prova a identidade da pessoa, e a urna só compara a digital com o cadastro da própria seção. Biometria da mesma pessoa em duas seções não é observável.
5. **Densidade.** O cadastro público não traz título por eleitor, então D foi medido contra os mesários do próprio censo, com leave-one-out. O modelo de densidade por eleitorado foi refutado em quatro UFs completas (a densidade local é 10 a 100 vezes maior).
6. **Desvios de procedimento.**
   - O nulo recalculado na rodada completa difere do congelado em cerca de 0,1% nas médias de simulação (a ordem de um conjunto Python não era determinística), sem diferença nos parâmetros analíticos. O hash congelado está em `registro/parametros_2t2026.sha256`.
   - Li os totais agregados de colisões antes de decidir os passos seguintes.
   - Errata E06-1 (universo do painel) é posterior a essa leitura.
   - Alterações de desempenho em `votos.py`, `painel.py` e `cache_brutos.py` posteriores ao congelamento não mudam definição, limiar ou regra.
7. **Tabela por UF** soma todas as faixas e é dominada pela faixa A.
8. **Códigos de carga.** O discriminador de F4 usa só código de carga 1 e urna efetivada; o flashcard é compartilhado por desenho (88 cartões para 2.270 seções no Acre).
9. **Confundidores.** Mesário que é eleitor de outra seção: flags `eleitor_secao_a/b`. Substituição no mesmo dia: faixas A e de intervalo. Restart ou contingência: nenhuma colisão excluída. Título de eleitor confundido com mesário: eliminado, porque o log não grava o título do eleitor. Prorrogação até as 19h: seção 7.

## 13 ARQUIVOS

`resultados/2026_t2/` (títulos pseudonimizados por HMAC-SHA256): `colisoes.csv`, `colisoes_caso.csv`, `bloqueios.csv.gz`, `quase_duplicados.csv`, `votos_outlier.csv`, `painel_colisoes.csv`, `painel_local.csv.gz`, tabelas por faixa, período e UF, `D_por_uf.csv`, `D_por_zona.csv`, `horarios_registro.csv`, `teste_conjunto.json`, `teste_caso_resumo.json`, `parametros.json`. Protocolos: 03 a 07 e errata 08 em `protocolos/`. Código e hashes: `src/`, `tests/`, `registro/HASHES_CODIGO_v5.txt`.
