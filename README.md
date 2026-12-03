# GT3 em camadas

Estudo de página 3D com rolagem: um Mercedes-AMG GT3 Evo que gira, se abre em seis camadas (vista explodida), vira planta técnica e tem um jogo de largada.

Feito com [three.js](https://threejs.org) (r158) e [anime.js](https://animejs.com) (v4), num único `index.html`.

## Rodar localmente

O modelo é carregado com `fetch`, então a página precisa de um servidor (abrir o arquivo direto no navegador não funciona):

```bash
npx serve .
# ou
python3 -m http.server
```

## Arquivos

- `index.html`: a página inteira (HTML, CSS e JS).
- `car.txt`: o modelo 3D em GLB, comprimido (texturas WebP 1024 px, geometria quantizada e simplificada) e codificado em base64. A página decodifica o arquivo no navegador.

## Créditos

- **Modelo 3D:** "Mercedes AMG GT3 Evo 2020" por [vecarz](https://sketchfab.com/heynic), a partir do modelo original de Gin Kern Creative Cloud, sob licença [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). [Página do modelo](https://sketchfab.com/3d-models/mercedes-amg-gt3-evo-2020-wwwvecarzcom-39e77243109f4e5cb7134b6f31c8f619). Alterações: compressão, peças reagrupadas em camadas, opção de pintura lisa.
- **Dados técnicos:** fontes listadas na seção "Créditos e fontes" da página.

Projeto de estudo não oficial, sem relação com a Mercedes-AMG ou a Red Bull. Mercedes-AMG, AMG e Red Bull são marcas dos seus donos.
