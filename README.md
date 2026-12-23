# Buquê para meu bem

Buquê de lírios em 3D desenhado só com letras, direto no navegador.

- Arraste para girar, use a pinça (ou a roda do mouse) para aproximar
- Toque numa flor para ela fechar e abrir
- Chegue perto para ler a mensagem nas pétalas

## Como rodar

Abra o `index.html` num navegador com WebGL2. Não tem instalação nem build.

## Como funciona

1. Pétalas, folhas e estames são uma mesma superfície curvada por fórmula no vertex shader.
2. A cena é desenhada numa imagem pequena, com a cor e o tipo de material de cada ponto.
3. Um segundo shader troca cada célula dessa imagem por um caractere colorido.

A mensagem fica na constante `MENSAGEM`, no `index.html`.
