# Minha coleção de camisas

Catálogo pessoal da minha coleção de camisas de futebol.

## Categorias
- **Seleções**, **Camisas de goleiro**, **Loco Abreu**, **Club of Pioneers** e **Outros clubes**: mapa-múndi; cada país pintado pela quantidade de camisas, clique para ver as camisas do país.
- **Cruzeiro** e **Santiago Wanderers**: linha do tempo por temporada.
- Uma camisa de goleiro pode estar em qualquer categoria (caixa "Goalkeeper shirt") e aparece também na aba de goleiro.

## Campos de cada camisa
- **Iguais ao Hyfe** (mesma ordem): Club, Team, League, Flock (número e sobrenome), Season, Style, Feature, Version, Patch, Supplier, 3 cores, Sponsor, Trading.
- **Da página**: categoria, goleiro, país, cidade, tamanho, estado, autografada, data de compra, onde comprei, preço, status no Hyfe e link, notas e fotos.

O botão "Copy for Hyfe" copia os dados da camisa na ordem do formulário do Hyfe.

## Onde ficam os dados
- Esta pasta tem a página inteira: `shirts.json` (todas as camisas) e `img/` (as fotos, reduzidas para 1000 px).
- Aberta fora do Claude (GitHub Pages, ou embutida na loja em garrinchashirts.com/pages/colecao-pessoal), a página só mostra a coleção; não dá para editar.
- Para editar, use a versão no Claude. Depois de mudanças, gere de novo `shirts.json` e as fotos e publique aqui.
- Site: https://guigalhano.github.io/shirtvault/minha-colecao/

## Arquivos
- `index.html`: a página inteira (HTML, CSS e JavaScript, sem build).
- `shirts.json`: as camisas (um objeto por camisa, com os campos do Hyfe e da página).
- `img/`: fotos das camisas, com o id da foto como nome.
- `countries.json`: geometria do mapa ([world-atlas](https://github.com/topojson/world-atlas) 50m, Natural Earth, domínio público).

## Rodar localmente
```bash
python3 -m http.server 8000
```
Abra http://localhost:8000/minha-colecao/.
