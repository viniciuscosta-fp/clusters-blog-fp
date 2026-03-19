# Mindmap Blog Fluencypass

Aplicação interativa para visualizar clusters e subclusters do blog Fluencypass, com suporte a múltiplas métricas (URLs, impressões, cliques, visitas, conversões, etc.).

## Como rodar

### Pré-requisitos
- **Node.js** 18+ instalado ([download](https://nodejs.org))

### Passo a passo

```bash
# 1. Entre na pasta do projeto
cd mindmap-project

# 2. Instale as dependências
npm install

# 3. Rode o servidor de desenvolvimento
npm run dev
```

A aplicação abre em `http://localhost:5173`.

## Como usar

1. **Sem dados**: a aplicação já abre com a contagem de URLs por cluster/subcluster.
2. **Com dados**: preencha o template CSV (ou XLSX) com métricas do GSC/GA4 e arraste para a área de upload.
3. **Métricas**: use os botões no topo para alternar entre URLs, Impressões, Cliques, CTR, Posição Média, Visitas, Tempo Médio, Bounce Rate e Conversões.
4. **Ordenação**: clusters e subclusters se reordenam automaticamente pela métrica selecionada.

## Template de dados

O arquivo `template_mindmap_dados.csv` (ou `.xlsx`) já vem com as 621 URLs classificadas. Preencha as colunas de métricas:

| Coluna | Fonte | Como obter |
|--------|-------|-----------|
| Impressões | GSC | Desempenho > Páginas > Exportar |
| Cliques | GSC | Desempenho > Páginas > Exportar |
| CTR (%) | GSC | Desempenho > Páginas > Exportar |
| Posição Média | GSC | Desempenho > Páginas > Exportar |
| Visitas | GA4 | Relatórios > Páginas e telas |
| Tempo Médio (s) | GA4 | Relatórios > Páginas e telas |
| Bounce Rate (%) | GA4 | Relatórios > Páginas e telas |
| Conversões | GA4/CRM | Relatórios > Conversões |

## Build para produção

```bash
npm run build    # gera a pasta dist/
npm run preview  # visualiza o build
```

A pasta `dist/` pode ser hospedada em qualquer serviço estático (Vercel, Netlify, GitHub Pages, etc.).
