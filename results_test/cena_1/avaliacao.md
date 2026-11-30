# Avaliação da cena cena_1

Comparação do `result.json` com o `ground_truth.json` (o ground truth só é lido pelo avaliador).

## Número de caixas

No `result.json`: encontradas 2, reais 2: o número de caixas encontrado está certo.

## Parte 1 - Registo

Erro de cada câmara: E = T_gt⁻¹ · T_est; translação = norma da translação de E, rotação = ângulo da rotação de E (o mesmo de R_estᵀ R_gt).

| câmara | erro de translação (mm) | erro de rotação (°) |
|---|---|---|
| 000 | 0.00 | 0.000 |
| 001 | 0.75 | 0.038 |
| 002 | 0.98 | 0.016 |
| 003 | 1.10 | 0.018 |
| média (sem a 000) | 0.94 | 0.024 |
| máximo | 1.10 | 0.038 |

## Parte 2 - Segmentação

Para avaliar só a segmentação (sem os erros do registo), as nuvens foram juntadas com as poses verdadeiras e as Partes 2 e 3 correram sobre essa nuvem (em `partes_gt/`). Os pontos de cada caixa verdadeira são os que ficam dentro dela, com 5 mm de margem.

Caixas encontradas: 2, reais: 2 (2 conjuntos de pontos).

| caixa verdadeira | conjunto | pontos do conjunto | precisão | recall |
|---|---|---|---|---|
| 0 | 0 | 12724 | 0.993 | 0.690 |
| 1 | 1 | 5593 | 0.988 | 0.659 |
| média | | | 0.991 | 0.674 |

## Parte 3 - Caixas

Erros de cada caixa verdadeira em relação à caixa estimada associada (maior IoU 3D), no referencial do mundo; o yaw e as dimensões têm em conta as simetrias da caixa. dL, dW, dH = estimado − verdadeiro.

### otimização (result.json)

| caixa verdadeira | caixa estimada | posição (mm) | altura z (mm) | yaw (°) | dL (mm) | dW (mm) | dH (mm) | IoU 3D |
|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 0.7 | 0.1 | 0.00 | -0.5 | -0.2 | -0.4 | 0.987 |
| 1 | 0 | 0.3 | 0.1 | 0.20 | -0.3 | -2.6 | 0.1 | 0.980 |

IoU 3D médio: **0.984** (uma caixa verdadeira sem caixa estimada conta com IoU 0).

### bounding box (partes/ajuste.npz)

| caixa verdadeira | caixa estimada | posição (mm) | altura z (mm) | yaw (°) | dL (mm) | dW (mm) | dH (mm) | IoU 3D |
|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 2.9 | 0.1 | 0.05 | 6.9 | 1.9 | 1.6 | 0.924 |
| 1 | 0 | 1.8 | 0.1 | 0.11 | 6.9 | -2.9 | 3.1 | 0.914 |

IoU 3D médio: **0.919** (uma caixa verdadeira sem caixa estimada conta com IoU 0).


## Extra - Fotometria

cor_000 = s · cor + b de cada imagem, em relação à imagem 000 (o verdadeiro vem do campo `photometry` do ground truth: s = s_000 / s_k, b = b_000 − s_000 · b_k / s_k):

| imagem | s estimado | s verdadeiro | erro de s | b estimado | b verdadeiro | erro de b |
|---|---|---|---|---|---|---|
| 000 | 1.000 | 1.000 | 0.000 | +0.000 | +0.000 | 0.000 |
| 001 | 0.891 | 0.895 | 0.004 | +0.017 | +0.014 | 0.003 |
| 002 | 1.013 | 1.018 | 0.005 | +0.080 | +0.077 | 0.003 |
| 003 | 1.171 | 1.179 | 0.007 | +0.051 | +0.048 | 0.004 |
| média (sem a 000) | | | 0.005 | | | 0.003 |

### Efeito na segmentação por cor (Nível 4)

A Parte 2 correu três vezes sobre a nuvem junta com as poses verdadeiras (em `partes_gt_fotometria/`), com as cores sem correção, com a correção estimada e com a correção verdadeira. Erro de cor = diferença média de cor (0 a 1) entre os pontos vistos por duas câmaras. Os conjuntos de pontos são só os da Parte 2 (clusters e grupos de cor, sem a geometria da Parte 3).

| cores | erro de cor | caixas estimadas | clusters separados por cor | conjuntos | precisão | recall | caixas sem conjunto |
|---|---|---|---|---|---|---|---|
| sem correção | 0.1139 | 2 de 2 | 1 de 1 | 2 | 0.990 | 0.674 | 0 |
| s e b estimados | 0.0231 | 2 de 2 | 1 de 1 | 2 | 0.990 | 0.674 | 0 |
| s e b verdadeiros | 0.0232 | 2 de 2 | 1 de 1 | 2 | 0.990 | 0.674 | 0 |
