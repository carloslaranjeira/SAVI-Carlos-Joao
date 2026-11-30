# Avaliação da cena cena_5

Comparação do `result.json` com o `ground_truth.json` (o ground truth só é lido pelo avaliador).

## Número de caixas

No `result.json`: encontradas 3, reais 3: o número de caixas encontrado está certo.

## Parte 1 - Registo

Erro de cada câmara: E = T_gt⁻¹ · T_est; translação = norma da translação de E, rotação = ângulo da rotação de E (o mesmo de R_estᵀ R_gt).

| câmara | erro de translação (mm) | erro de rotação (°) |
|---|---|---|
| 000 | 0.00 | 0.000 |

## Parte 2 - Segmentação

Para avaliar só a segmentação (sem os erros do registo), as nuvens foram juntadas com as poses verdadeiras e as Partes 2 e 3 correram sobre essa nuvem (em `partes_gt/`). Os pontos de cada caixa verdadeira são os que ficam dentro dela, com 5 mm de margem.

Caixas encontradas: 3, reais: 3 (3 conjuntos de pontos).

| caixa verdadeira | conjunto | pontos do conjunto | precisão | recall |
|---|---|---|---|---|
| 0 | 0 | 5574 | 0.999 | 0.690 |
| 1 | 1 | 2901 | 0.999 | 0.741 |
| 2 | 2 | 3719 | 0.998 | 0.810 |
| média | | | 0.999 | 0.747 |

## Parte 3 - Caixas

Erros de cada caixa verdadeira em relação à caixa estimada associada (maior IoU 3D), no referencial do mundo; o yaw e as dimensões têm em conta as simetrias da caixa. dL, dW, dH = estimado − verdadeiro.

### otimização (result.json)

| caixa verdadeira | caixa estimada | posição (mm) | altura z (mm) | yaw (°) | dL (mm) | dW (mm) | dH (mm) | IoU 3D |
|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 1.8 | -0.0 | 0.01 | -4.1 | -2.2 | 0.1 | 0.975 |
| 1 | 1 | 1.0 | 0.1 | 0.10 | 1.4 | -0.5 | -0.3 | 0.981 |
| 2 | 2 | 2.7 | -0.0 | 0.00 | -4.0 | -4.0 | 0.2 | 0.956 |

IoU 3D médio: **0.970** (uma caixa verdadeira sem caixa estimada conta com IoU 0).

### bounding box (partes/ajuste.npz)

| caixa verdadeira | caixa estimada | posição (mm) | altura z (mm) | yaw (°) | dL (mm) | dW (mm) | dH (mm) | IoU 3D |
|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 12.1 | -0.0 | 1.85 | -1.5 | -9.9 | 2.9 | 0.853 |
| 1 | 1 | 5.4 | 3.4 | 0.28 | -1.4 | -1.6 | -1.9 | 0.846 |
| 2 | 2 | 7.5 | -0.0 | 1.05 | -2.7 | -3.1 | 3.9 | 0.855 |

IoU 3D médio: **0.851** (uma caixa verdadeira sem caixa estimada conta com IoU 0).


## Extra - Fotometria

cor_000 = s · cor + b de cada imagem, em relação à imagem 000 (o verdadeiro vem do campo `photometry` do ground truth: s = s_000 / s_k, b = b_000 − s_000 · b_k / s_k):

| imagem | s estimado | s verdadeiro | erro de s | b estimado | b verdadeiro | erro de b |
|---|---|---|---|---|---|---|
| 000 | 1.000 | 1.000 | 0.000 | +0.000 | +0.000 | 0.000 |
