# Avaliação da cena cena_2

Comparação do `result.json` com o `ground_truth.json` (o ground truth só é lido pelo avaliador).

## Número de caixas

No `result.json`: encontradas 2, reais 2: o número de caixas encontrado está certo.

## Parte 1 - Registo

Erro de cada câmara: E = T_gt⁻¹ · T_est; translação = norma da translação de E, rotação = ângulo da rotação de E (o mesmo de R_estᵀ R_gt).

| câmara | erro de translação (mm) | erro de rotação (°) |
|---|---|---|
| 000 | 0.00 | 0.000 |
| 001 | 0.54 | 0.017 |
| 002 | 5.94 | 0.406 |
| média (sem a 000) | 3.24 | 0.211 |
| máximo | 5.94 | 0.406 |

## Parte 2 - Segmentação

Para avaliar só a segmentação (sem os erros do registo), as nuvens foram juntadas com as poses verdadeiras e as Partes 2 e 3 correram sobre essa nuvem (em `partes_gt/`). Os pontos de cada caixa verdadeira são os que ficam dentro dela, com 5 mm de margem.

Caixas encontradas: 2, reais: 2 (2 conjuntos de pontos).

| caixa verdadeira | conjunto | pontos do conjunto | precisão | recall |
|---|---|---|---|---|
| 0 | 0 | 7652 | 0.988 | 0.675 |
| 1 | 1 | 4261 | 0.991 | 0.696 |
| média | | | 0.989 | 0.685 |

## Parte 3 - Caixas

Erros de cada caixa verdadeira em relação à caixa estimada associada (maior IoU 3D), no referencial do mundo; o yaw e as dimensões têm em conta as simetrias da caixa. dL, dW, dH = estimado − verdadeiro.

### otimização (result.json)

| caixa verdadeira | caixa estimada | posição (mm) | altura z (mm) | yaw (°) | dL (mm) | dW (mm) | dH (mm) | IoU 3D |
|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 1.8 | 0.0 | 0.05 | -1.6 | 3.0 | -0.3 | 0.965 |
| 1 | 1 | 7.2 | -0.0 | 0.28 | -2.4 | -17.8 | 0.3 | 0.873 |

IoU 3D médio: **0.919** (uma caixa verdadeira sem caixa estimada conta com IoU 0).

### bounding box (partes/ajuste.npz)

| caixa verdadeira | caixa estimada | posição (mm) | altura z (mm) | yaw (°) | dL (mm) | dW (mm) | dH (mm) | IoU 3D |
|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 2.4 | 0.0 | 0.24 | 4.7 | 5.0 | 2.8 | 0.921 |
| 1 | 1 | 6.6 | -0.0 | 0.07 | 3.6 | -14.6 | 2.8 | 0.860 |

IoU 3D médio: **0.890** (uma caixa verdadeira sem caixa estimada conta com IoU 0).


## Extra - Fotometria

cor_000 = s · cor + b de cada imagem, em relação à imagem 000 (o verdadeiro vem do campo `photometry` do ground truth: s = s_000 / s_k, b = b_000 − s_000 · b_k / s_k):

| imagem | s estimado | s verdadeiro | erro de s | b estimado | b verdadeiro | erro de b |
|---|---|---|---|---|---|---|
| 000 | 1.000 | 1.000 | 0.000 | +0.000 | +0.000 | 0.000 |
| 001 | 0.863 | 0.865 | 0.002 | -0.022 | -0.024 | 0.002 |
| 002 | 1.211 | 1.216 | 0.006 | -0.049 | -0.053 | 0.004 |
| média (sem a 000) | | | 0.004 | | | 0.003 |

### Efeito na segmentação por cor (Nível 4)

A Parte 2 correu três vezes sobre a nuvem junta com as poses verdadeiras (em `partes_gt_fotometria/`), com as cores sem correção, com a correção estimada e com a correção verdadeira. Erro de cor = diferença média de cor (0 a 1) entre os pontos vistos por duas câmaras. Os conjuntos de pontos são só os da Parte 2 (clusters e grupos de cor, sem a geometria da Parte 3).

| cores | erro de cor | caixas estimadas | clusters separados por cor | conjuntos | precisão | recall | caixas sem conjunto |
|---|---|---|---|---|---|---|---|
| sem correção | 0.1097 | 2 de 2 | 0 de 1 | 1 | 0.635 | 0.675 | 1 |
| s e b estimados | 0.0159 | 2 de 2 | 0 de 1 | 1 | 0.635 | 0.675 | 1 |
| s e b verdadeiros | 0.0159 | 2 de 2 | 0 de 1 | 1 | 0.635 | 0.675 | 1 |
