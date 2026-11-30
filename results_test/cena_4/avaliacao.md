# Avaliação da cena cena_4

Comparação do `result.json` com o `ground_truth.json` (o ground truth só é lido pelo avaliador).

## Número de caixas

No `result.json`: encontradas 3, reais 3: o número de caixas encontrado está certo.

## Parte 1 - Registo

Erro de cada câmara: E = T_gt⁻¹ · T_est; translação = norma da translação de E, rotação = ângulo da rotação de E (o mesmo de R_estᵀ R_gt).

| câmara | erro de translação (mm) | erro de rotação (°) |
|---|---|---|
| 000 | 0.00 | 0.000 |
| 001 | 0.30 | 0.018 |
| média (sem a 000) | 0.30 | 0.018 |
| máximo | 0.30 | 0.018 |

## Parte 2 - Segmentação

Para avaliar só a segmentação (sem os erros do registo), as nuvens foram juntadas com as poses verdadeiras e as Partes 2 e 3 correram sobre essa nuvem (em `partes_gt/`). Os pontos de cada caixa verdadeira são os que ficam dentro dela, com 5 mm de margem.

Caixas encontradas: 3, reais: 3 (3 conjuntos de pontos).

| caixa verdadeira | conjunto | pontos do conjunto | precisão | recall |
|---|---|---|---|---|
| 0 | 0 | 6631 | 0.993 | 0.713 |
| 1 | 2 | 2366 | 0.987 | 0.695 |
| 2 | 1 | 5290 | 0.996 | 0.735 |
| média | | | 0.992 | 0.714 |

## Parte 3 - Caixas

Erros de cada caixa verdadeira em relação à caixa estimada associada (maior IoU 3D), no referencial do mundo; o yaw e as dimensões têm em conta as simetrias da caixa. dL, dW, dH = estimado − verdadeiro.

### otimização (result.json)

| caixa verdadeira | caixa estimada | posição (mm) | altura z (mm) | yaw (°) | dL (mm) | dW (mm) | dH (mm) | IoU 3D |
|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 5.2 | -0.0 | 0.02 | -8.4 | 5.4 | 0.1 | 0.916 |
| 1 | 2 | 4.7 | -0.0 | 0.41 | -10.8 | 1.4 | 0.4 | 0.916 |
| 2 | 1 | 4.4 | -0.0 | 0.52 | 0.6 | -2.3 | 0.0 | 0.947 |

IoU 3D médio: **0.927** (uma caixa verdadeira sem caixa estimada conta com IoU 0).

### bounding box (partes/ajuste.npz)

| caixa verdadeira | caixa estimada | posição (mm) | altura z (mm) | yaw (°) | dL (mm) | dW (mm) | dH (mm) | IoU 3D |
|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 5.1 | -0.0 | 0.90 | -0.6 | 2.5 | 2.1 | 0.899 |
| 1 | 2 | 27.5 | -0.0 | 2.19 | -1.9 | 29.4 | 15.8 | 0.551 |
| 2 | 1 | 5.5 | -0.0 | 0.03 | -2.4 | -1.6 | 2.4 | 0.909 |

IoU 3D médio: **0.786** (uma caixa verdadeira sem caixa estimada conta com IoU 0).


## Extra - Fotometria

cor_000 = s · cor + b de cada imagem, em relação à imagem 000 (o verdadeiro vem do campo `photometry` do ground truth: s = s_000 / s_k, b = b_000 − s_000 · b_k / s_k):

| imagem | s estimado | s verdadeiro | erro de s | b estimado | b verdadeiro | erro de b |
|---|---|---|---|---|---|---|
| 000 | 1.000 | 1.000 | 0.000 | +0.000 | +0.000 | 0.000 |
| 001 | 1.000 | 1.000 | 0.000 | -0.000 | +0.000 | 0.000 |
| média (sem a 000) | | | 0.000 | | | 0.000 |
