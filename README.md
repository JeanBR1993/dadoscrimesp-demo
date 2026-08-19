# 📊 DadosCrimeSP — 25 anos de criminalidade de São Paulo em mapa interativo

> Plataforma que transforma os boletins de ocorrência oficiais da SSP-SP em mapa interativo, dashboards por delegacia e um índice de criminalidade comparável entre regiões.
>
> **🔴 Em produção: [dadoscrimesp.com.br](https://dadoscrimesp.com.br)**

<img width="2245" height="1053" alt="image" src="https://github.com/user-attachments/assets/8598bf06-fe8a-4f70-bb19-e77a3a95182b" />

## Os dados

- Fonte oficial: API da **SSP-SP** (Portal da Segurança Pública)
- **618 mil registros** processados · **12,5 milhões de ocorrências criminais** somadas
- Série histórica de **25 anos (2002–2026)**, granularidade mensal
- **94 delegacias** da capital · **23 tipos de crime**
- **ETL 100% automatizado**: cron mensal com retry/backoff e atualização transacional em lote — última execução processou 51.888 registros sem intervenção humana

## O índice de criminalidade

Cada área recebe um índice que **pondera os crimes pela gravidade** (latrocínio pesa mais que furto), com pesos derivados da pena média no Código Penal e **metodologia pública documentada** no site — transparência em vez de black box.

## Geoprocessamento

Áreas de cobertura das delegacias geradas por **polígonos de Voronoi (scipy)** recortados pelo contorno oficial do município (GeoJSON do IBGE, shapely), renderizadas como mapa coroplético em 4 faixas (Crítico/Alto/Médio/Baixo).

## Funcionalidades

- Mapa interativo (Leaflet) com markers e/ou áreas, filtros combinados crime × ano
- Dashboard por delegacia: evolução anual, variação, distribuição por crime, comparação mensal (Chart.js)
- API JSON própria com agregação no banco, cache Redis e rate limiting
- Acessibilidade: alto contraste e fonte OpenDyslexic

## Stack

Python · Django · PostgreSQL · Redis · pandas · scipy/shapely · Leaflet · Chart.js · Docker · Nginx · Cloudflare

## Sobre este repositório

Repositório de **vitrine técnica**. Código-fonte **privado**. A demonstração funcional é o site aberto: **[dadoscrimesp.com.br](https://dadoscrimesp.com.br)**.

**Autor:** [Jean Carlo](https://www.linkedin.com/in/jean-carlo1993/) — projeto solo, do ETL ao deploy.
