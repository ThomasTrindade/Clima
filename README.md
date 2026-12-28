# Clima

Aplicação para consultar o clima atual de uma cidade. A busca usa a API de geocodificação da Open-Meteo e, em seguida, a previsão do tempo com os dados do momento.

**Site:** [https://thomastrindade.github.io/Clima/](https://thomastrindade.github.io/Clima/)

## O que o projeto mostra

- Temperatura e sensação térmica
- Umidade
- Precipitação e probabilidade de chuva
- Velocidade e direção do vento
- Descrição do tempo a partir do código meteorológico

Enquanto a consulta acontece, a interface entra em estado de carregamento. Se a cidade não for encontrada ou a API falhar, a tela mostra o erro em vez de um resultado vazio.

## Tecnologias

- TypeScript
- Vite
- Open-Meteo (geocodificação e previsão)
- GitHub Pages

## Como executar

```bash
npm install
npm run dev
```

Para gerar a versão de produção:

```bash
npm run build
npm run preview
```
