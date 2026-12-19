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
A versão que funciona é a página no Claude: lá as camisas e as fotos ficam salvas.
Esta pasta guarda o código. Aberta fora do Claude (por exemplo no GitHub Pages), a página mostra o layout e o mapa, mas não salva nem carrega camisas.
Para ter uma cópia dos dados, use **Export** na página (JSON ou CSV). O JSON pode ser carregado de volta com **Import**.

## Arquivos
- `index.html`: a página inteira (HTML, CSS e JavaScript, sem build).
- `countries.json`: geometria do mapa ([world-atlas](https://github.com/topojson/world-atlas) 50m, Natural Earth, domínio público).

## Rodar localmente
```bash
python3 -m http.server 8000
```
Abra http://localhost:8000/minha-colecao/.
