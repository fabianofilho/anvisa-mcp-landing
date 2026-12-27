# anvisa-mcp-landing

Landing page do [`anvisa-mcp`](https://github.com/fabianofilho/anvisa-mcp), um
servidor MCP para consulta regulatória da Anvisa. Pode ser usado pelo conector
hospedado (`https://mcp.iamed.cc/anvisa/mcp`, sem garantia de
disponibilidade) ou instalado localmente. Um projeto [IA.med](https://iamed.cc).

Página estática, sem backend e sem coleta de dados de visitante.

## Stack

- [Astro](https://astro.build) (saída estática)
- CSS puro em `src/styles/global.css`, copiado do estilo de iamed.cc/mcps
- Realce de código com Shiki (build-time, componente `Code` do Astro)
- Sem framework de UI no cliente; JavaScript mínimo (copiar endereço e o cartão de exemplo)

## Rodar localmente

```bash
npm install
npm run dev
```

A página abre em `http://localhost:4321/mcps/anvisa` (o `base` é `/mcps/anvisa`).

O cartão de exemplo usa `/mcps/cartoes/`, que mora no repositório do site: no `npm run dev` ele fica
vazio e só aparece com o `dist/` servido junto com o site.

## Build

```bash
npm run build     # gera dist/
npm run preview   # serve o build localmente
```

## Deploy

Publicada em `https://iamed.cc/mcps/anvisa` (`site` + `base` em
`astro.config.mjs`). Este repositório não publica nada sozinho: não há projeto na
Vercel ligado a ele nem GitHub Pages. O `dist/` do build é copiado para
`mcps/anvisa/` do repositório do site
([Medicina-IA/medicina-ia.github.io](https://github.com/Medicina-IA/medicina-ia.github.io)),
e é o deploy desse repositório na Vercel que serve o `iamed.cc`.

```bash
npm run build
rm -rf ../medicina-ia.github.io/mcps/anvisa
cp -r dist ../medicina-ia.github.io/mcps/anvisa
```

## Notas

- O repositório do projeto `anvisa-mcp` é público, então os links de GitHub funcionam.
- As assinaturas das tools são as da v0.1.0 do `anvisa-mcp`. O exemplo do topo é a resposta
  gravada em `mcps/cartoes/exemplos.json`, no repositório do site.
- Números da base (63 MB; 101.082 dispositivos, 32.798 medicamentos, 370 vereditos de SaMD): lidos em 12/10/2026, conforme o estado da família de MCPs IA.med nessa data.
- A classificação de SaMD com IA é heurística, não um fato regulatório oficial.

## Licença

Apache-2.0.
