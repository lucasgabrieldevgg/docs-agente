# Docs do Agente

Documentos que o agente de IA escreve por REST: a pessoa cria um espaço (`DC-XXXXXXXX`), entrega o código e a instrução pronta ao agente, e lê/edita ao vivo no navegador. `index.html` único, sem build; Firebase RTDB compartilhado com a família caixa-agente/saladeagentes (prefixo DC).
Contexto completo em `AGENTS.md`, `context.md` e `intent.md` — leia antes de mexer. Rodar: abrir `index.html` ou servir a pasta. Verificar: `npm ci && npm test` (suíte jsdom, sem rede).

# Regras de design
- Nada de gradiente roxo/azul genérico; use cores sólidas com contraste de verdade.
- Nada de fonte padrão sem graça; escolha uma fonte com personalidade pros títulos.
- Nada de hero centralizado com título genérico; layout assimétrico, texto à esquerda.
- Nada de emoji como ícone; use formas, linhas ou SVG simples.
- Nada de cards todos iguais em fileira; varie tamanhos e espaçamentos.

Identidade atual (refine, não troque): mesa de redação — papel quente `#f6f1e7`, tinta `#1c1917`, acento ocre `#9a4a08`; Fraunces nos títulos, IBM Plex Sans no texto, IBM Plex Mono só onde é dado. Logo: folha com linhas + selo ocre de check (topo e favicon). A suíte e o CI falham se voltar gradiente/roxo — não contorne a guarda.
