# assets

Coloque aqui a sua foto de perfil com o nome **`foto-eduarda.jpg`**.

- A página Perfil (`#perfil`) procura por `assets/foto-eduarda.jpg`.
- Recorte em retrato, proporção 4:5 (ex.: 800 x 1000 px). O CSS usa
  `object-fit: cover`, então qualquer proporção funciona, mas 4:5 evita corte feio.
- Se o arquivo não existir, o `onerror` da `<img>` remove a imagem e aparecem
  as iniciais "EW" sobre o roxo da marca.
