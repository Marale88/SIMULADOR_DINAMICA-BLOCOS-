# Simulador de Dinamica - Blocos

Aplicacao web em React + Vite para estudos de dinamica com blocos, forcas, atrito, deformacao, plano inclinado, movimento no tempo e pista segmentada.

## Recursos principais

- Analise de forcas em superficie horizontal.
- Analise de blocos lado a lado ou empilhados.
- Plano inclinado com decomposicao do peso, normal, atrito e forca resultante.
- Movimento no tempo com posicao, velocidade e aceleracao.
- Graficos retro de Posicao x Tempo, Velocidade x Tempo e Aceleracao x Tempo.
- Pista segmentada com reta inferior, rampa e reta superior.
- Posicionamento inicial dos corpos A e B nos pontos 1, 2, 3 ou por coordenada `s`.
- Resultados de dimensoes, areas, volumes, atrito, tensoes e deformacao elastica.

## Rodar localmente

```bash
npm install
npm run dev
```

Depois acesse a URL indicada pelo Vite, normalmente:

```text
http://localhost:5173/
```

## Publicacao no GitHub Pages

Este repositorio inclui o workflow:

```text
.github/workflows/deploy.yml
```

Para publicar:

1. Abra `Settings > Pages`.
2. Em `Build and deployment`, selecione `GitHub Actions`.
3. Envie uma alteracao para a branch `main`.

URL esperada apos a publicacao:

```text
https://marale88.github.io/SIMULADOR_DINAMICA-BLOCOS-/
```
