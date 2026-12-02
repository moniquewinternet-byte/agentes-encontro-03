# Kit de skills pra criar site profissional

Este arquivo instala pra você 25 skills que deixam um site com cara profissional
no Claude Code. Você não precisa copiar comando nenhum.

## Como usar

1. Abra este arquivo numa conversa do Claude Code (arrasta ou cola aqui).
2. Escreve: **"instala todas as skills desse arquivo"**.
3. O Claude roda tudo sozinho (vai pedir pra você autorizar rodar no terminal,
   é só confirmar).
4. Quando terminar, escreve o site que você quer. Exemplo:
   *"Cria um site pra minha loja de brigadeiro, clima aconchegante, com os
   sabores e um botão de pedido no WhatsApp."*

---

## Instruções para o Claude

Se você é o Claude lendo este arquivo, faça o seguinte:

1. Instale as 25 skills rodando cada comando abaixo no terminal, uma por uma.
2. No fim, liste quais instalaram com sucesso e avise a pessoa que está pronto.
3. Depois pergunte que site ela quer criar, e conduza a criação usando as skills.

```bash
npx skills add anthropics/skills --skill frontend-design
npx skills add anthropics/skills --skill theme-factory
npx skills add moniquewinternet-byte/skills --skill acabamento-de-site
npx skills add addyosmani/agent-skills --skill frontend-ui-engineering
npx skills add anthropics/skills --skill web-artifacts-builder
npx skills add ConardLi/garden-skills --skill web-design-engineer
npx skills add vercel-labs/agent-skills --skill vercel-composition-patterns
npx skills add vercel/components.build --skill building-components
npx skills add vercel-labs/agent-skills --skill vercel-react-best-practices
npx skills add addyosmani/agent-skills --skill api-and-interface-design
npx skills add vercel-labs/agent-skills --skill vercel-react-view-transitions
npx skills add vercel-labs/agent-skills --skill writing-guidelines
npx skills add daniel-amekpoagbe/react-seo-skills --skill react-seo-skills
npx skills add anthropics/skills --skill canvas-design
npx skills add vercel-labs/agent-skills --skill web-design-guidelines
npx skills add addyosmani/agent-skills --skill security-and-hardening
npx skills add addyosmani/agent-skills --skill code-review-and-quality
npx skills add addyosmani/agent-skills --skill debugging-and-error-recovery
npx skills add addyosmani/agent-skills --skill code-simplification
npx skills add addyosmani/agent-skills --skill performance-optimization
npx skills add vercel-labs/agent-skills --skill vercel-optimize
npx skills add anthropics/skills --skill webapp-testing
npx skills add addyosmani/agent-skills --skill git-workflow-and-versioning
npx skills add vercel-labs/agent-skills --skill deploy-to-vercel
npx skills add addyosmani/agent-skills --skill shipping-and-launch
```

---

## Se aparecer "risco médio", pode ficar tranquilo

Na hora de instalar, o Claude faz uma varredura de segurança em cada skill.
Duas delas, `writing-guidelines` e `web-design-guidelines`, podem aparecer como
**risco médio**. Está tudo certo.

As duas são **oficiais da Vercel**, uma das maiores empresas de tecnologia da
web. Esse aviso vem de uma dependência interna com uma correção pendente, não de
algo perigoso no seu computador. Eu testei e escolhi manter as duas de
propósito, porque elas cuidam de duas coisas importantes: a acessibilidade do
site e a revisão do texto.

Se preferir, dá pra pular essas duas, o resto funciona do mesmo jeito.

---

## O que é cada skill

### Visual e identidade
- **frontend-design** — escolhe um visual com personalidade, sem cara de template.
- **theme-factory** — deixa cor e fonte consistentes no site todo.
- **acabamento-de-site** — cria do zero ou dá acabamento, com 15 referências em 8 passos.
- **frontend-ui-engineering** — interface responsiva e acessível, nível de produção.
- **web-artifacts-builder** — monta interface moderna com componentes prontos (React, Tailwind, shadcn).
- **web-design-engineer** — monta páginas, dashboards e protótipos bem acabados.

### Código e componentes
- **vercel-composition-patterns** — componentes que dá pra reaproveitar sem bagunçar o código.
- **building-components** — componentes acessíveis, com tokens e documentação.
- **vercel-react-best-practices** — deixa o código rápido e correto.
- **api-and-interface-design** — desenha a API, quando o site tem parte de dados.

### Movimento e texto
- **vercel-react-view-transitions** — animação suave nas trocas de tela.
- **writing-guidelines** — revisa o texto do site pra ficar claro e no tom certo.

### SEO, imagem e acessibilidade
- **react-seo-skills** — deixa o site achável no Google e nas IAs.
- **canvas-design** — cria arte e imagem (pôster, capa) em PNG e PDF.
- **web-design-guidelines** — confere acessibilidade e experiência.
- **security-and-hardening** — protege dados do usuário, formulário e integrações.

### Qualidade e manutenção
- **code-review-and-quality** — revisa o código antes de publicar.
- **debugging-and-error-recovery** — quando quebra, acha a causa raiz.
- **code-simplification** — deixa o código mais limpo e fácil de mexer.
- **git-workflow-and-versioning** — salva versões do site pra não perder o trabalho se algo quebrar.

### Performance, teste e publicação
- **performance-optimization** — mede e melhora a velocidade do site.
- **vercel-optimize** — auditoria de performance e custo num site já no ar.
- **webapp-testing** — testa o site clicando de verdade.
- **deploy-to-vercel** — publica o site e devolve o link.
- **shipping-and-launch** — checklist de pré-lançamento.

---

@moniquetecnologia · tecnologia na prática. resultados na vida.
