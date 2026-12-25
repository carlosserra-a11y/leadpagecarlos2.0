# leadpagecarlos 2.0

Landing page pessoal de Carlos Serra, com dois objetivos: conseguir estágio ou vaga júnior e vender a criação de sites. Tema "Gótico Cósmico", edição Surfista Prateado, em português e inglês.

Leia também as regras do Next.js do projeto: @AGENTS.md
Descrição completa das seções e decisões: `README.md`.

## Situação (25/12/2026)

- No ar: https://carlosserra-a11y.github.io/leadpagecarlos2.0/
- Última mudança no código: 19/10/2026.
- O workflow **Publicar** roda a cada push na `main` e toda segunda-feira, para incluir repositórios novos no Arquivo.
- Preços dos pacotes estão vazios de propósito e aparecem como "Sob consulta".

## Comandos

```bash
npm install
npm run dev         # http://localhost:3000/leadpagecarlos2.0/
npm run lint
npm run typecheck
npm run build       # gera out/ e grava a CSP
npm run servir      # versão final em http://127.0.0.1:4173/leadpagecarlos2.0/
npm test            # Playwright, depois do build
```

## Onde fica

- `lib/dados.ts`: contatos, projetos, repositórios, pacotes e todos os textos em PT e EN. Comece por aqui para mudar conteúdo.
- `app/globals.css`: cores e tokens.
- `components/hero/`: buraco negro (shaders em `shaders/`).
- `components/sections/`: seções da página.
- `ferramentas/`: scripts que geram CSP, logo, imagens do espaço e pôster.

## Decisões que devem ser mantidas

- Exportação estática com `basePath` `/leadpagecarlos2.0`: nada pode depender de servidor.
- Texto novo sempre nos dois idiomas.
- Nunca inventar clientes, números, depoimentos ou preços.
- Sem scripts de terceiros. A CSP usa hash de cada script, então sempre gere com `npm run build`.
- A cena 3D carrega só após a primeira interação. Sem WebGL ou com "reduzir movimento", ficam o pôster e o carrossel.
- Cores atuais são as do `README.md`. O `PROMPT-MESTRE.md` descreve a versão original, com disco dourado, e serve só como histórico.

## Próximos passos

- Preencher LinkedIn e currículo em `CONFIG` (`lib/dados.ts`): estão vazios, e campo vazio esconde o botão.
- Avaliar a entrada de projetos mais recentes na Galáxia de Projetos.
