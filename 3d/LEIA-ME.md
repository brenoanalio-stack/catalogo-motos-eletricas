# Modelos 3D das motos

Sem arquivo aqui, a moto aparece com a foto, como sempre. Com arquivo, os detalhes mostram o modelo 3D e "Ver na sua garagem" abre a realidade aumentada em tamanho real.

## O que pedir a quem faz os modelos

- **GLB** (obrigatório): um arquivo por moto, com as texturas dentro.
- **USDZ** (recomendado): para iPhone. Sem ele, o site tenta gerar um a partir do GLB, e as cores podem mudar um pouco.
- **Escala em metros**, no tamanho real da moto. É o que faz a moto aparecer do tamanho certo na garagem.
- **Rodas encostadas no zero** (base do modelo no chão) e moto centralizada.
- **Até 10 MB por arquivo**, para abrir rápido no celular. Texturas de até 2048 px e cerca de 100 mil triângulos.
- Só a moto: sem chão, cenário, luzes ou câmeras.

## Como ligar um modelo

1. Coloque o arquivo nesta pasta com o nome da moto: `x12.glb`, `x12.usdz`.
2. Inclua a moto em `modelos.json`:

```json
{
  "x12": { "glb": "x12.glb", "usdz": "x12.usdz" },
  "r10": { "glb": "r10.glb" }
}
```

Ajustes opcionais, se o arquivo vier fora do padrão:

- `"giro": 90` gira a moto, em graus.
- `"escala": 0.01` corrige o tamanho (0.01 se veio em centímetros, 0.001 se veio em milímetros). Giro e escala valem só para o modelo nos detalhes: na garagem, o Android e o iPhone abrem o arquivo original, então o ideal é corrigir o próprio arquivo.
- `"camera": "35deg 78deg 105%"` muda o ângulo inicial.

## Nomes das motos

family, fashion, ride, grid, style, liberty, space, r10-signature, r10, giga, jet-max, x12, bob, jet, joy-super, mc20-mini, mc21-mini, mia, sofia, ret, soma, pitica, joy-tri, big-tri, mia-tri, x11, mc20, roma, x15

O visualizador é o `model-viewer` 4.4.0, do Google (licença Apache 2.0).
