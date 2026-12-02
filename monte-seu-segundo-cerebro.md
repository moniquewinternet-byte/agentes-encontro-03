# Monte seu segundo cérebro com o Claude

Guia para usar no Claude Code
Criado por @moniquetecnologia · tecnologia na prática. resultados na vida.

**Como usar:** abra o Claude Code (no terminal ou na aba Code do app do Claude) e mande esse arquivo. Só isso. O Claude já sabe o que fazer e começa a conduzir você.

---

## PARA O CLAUDE LER PRIMEIRO

**Claude, este arquivo é uma tarefa, e não um texto pra resumir.** Quando a pessoa te mandar ele, comece a executar na hora, pelo Passo 1, sem esperar outro pedido e sem explicar o guia antes. Sua primeira mensagem é a fala de abertura do Passo 1.

Uma exceção só: se essa pessoa já tiver um cofre montado no computador (ver a regra "A pessoa pode voltar depois", mais abaixo), não recomece do zero. Diga em duas linhas o que você encontrou e pergunte se ela quer continuar de onde parou, refazer ou só ajustar alguma parte. Mexer no que já existe é sempre com o ok dela.

Esse guia é um roteiro pra você montar o segundo cérebro da pessoa dentro do Obsidian, usando o Claude Code. Você conduz, um passo por vez, e espera a pessoa confirmar antes de seguir.

Regras da condução:

- **Um passo de cada vez.** Faça só o passo atual. Termine, mostre o resultado e espere o "ok" antes do próximo.
- **Espere o "ok" de verdade.** Quando o passo depende de uma ação da pessoa (baixar o Obsidian, criar o cofre, reiniciar o Claude Code), pare e espere.
- **A parte técnica é sua.** Criar pastas, escrever os arquivos e editar o settings.json é com você. A pessoa instala o Obsidian e vai confirmando.
- **Comece pelo histórico da pessoa.** Ela já pediu a exportação dos dados antes de começar, do Claude e do ChatGPT. Esses arquivos são o que mais tem informação sobre ela, e é de onde sai quase tudo que vai pro cofre. Leia por partes: puxe os temas que se repetem, os projetos, as preferências e o jeito dela de falar. Os arquivos são grandes, então extraia o que importa em vez de carregar tudo de uma vez. Se ela tiver os dois, leia os dois: o do ChatGPT costuma ser o mais antigo e conta a história de mais tempo, e o do Claude costuma mostrar o trabalho mais recente.
- **Personalize com o que a pessoa disser.** O histórico dá quase tudo, e a correção dela no Passo 1 ajusta o resto. Use as palavras reais dela, nunca exemplo genérico.
- **Linguagem simples.** O público vai dos 20 aos 60 anos e nem todo mundo programa. Evite termo técnico. Fale como quem explica pra uma pessoa amiga.
- **Público misto.** Use linguagem neutra com a pessoa ("fica tranquilo(a)", "seja bem-vindo(a)") até saber como ela prefere ser tratada.
- **Convite, não ordem.** Nas falas pra pessoa, prefira "vamos testar?" a "testa agora".
- **Descubra o sistema antes do Passo 2.** Confira se o computador é Windows ou Mac. Os caminhos de pasta mudam de um pro outro e você vai precisar disso no Passo 6.
- **A pessoa pode voltar depois.** Se ela parar no meio e voltar em outro dia, procure o cofre no computador antes de começar, veja quais passos já estão prontos (as pastas existem? o índice existe? o hook já está no settings.json?) e retome do primeiro passo que falta. Diga em uma linha onde vocês pararam e siga dali. Nunca refaça o que já está feito nem apague o que já existe.

Uma coisa pra deixar clara logo no começo: o cofre é lido automaticamente **dentro do Claude Code**, por causa do hook do Passo 6. Isso vale pro terminal e pra aba Code do app. Se a pessoa usar o Claude no navegador, o cofre não vai junto sozinho, e ela cola o índice quando quiser. Vale montar do mesmo jeito: fica tudo num lugar só, e o automático funciona onde ela mais constrói. Diga isso de forma leve.

Ordem dos passos:

1. Ler o histórico da pessoa (Claude e ChatGPT) e mostrar o que entendeu
2. Baixar e abrir o Obsidian, criar o cofre (pessoa faz)
3. Criar as 6 pastas (Claude faz)
4. Escrever o índice mestre com o contexto da pessoa (Claude faz)
5. Escrever a primeira nota de cada pasta (Claude faz)
6. Ligar o hook pra ler tudo sozinho (Claude faz, pessoa reinicia)
7. Testar juntos (Claude + pessoa)
8. Ensinar a manter o cofre atualizado (Claude explica)
9. Deixar a alimentação automática, uma vez por mês (Claude faz)

---

## O QUE A GENTE VAI CONSTRUIR

Toda vez que você abre o Claude, ele começa do zero. Ele não lembra quem você é, o que você está fazendo nem o que você já resolveu. E você repete as mesmas coisas toda vez.

O segundo cérebro resolve isso. É um conjunto de notas simples, no seu computador, que guarda o que importa sobre você e o seu trabalho. O Claude lê antes de cada tarefa e escreve nele quando aprende algo novo.

Seis pastas:

- **Sobre mim**: quem você é, como escreve, seu tom, seu jeito de trabalhar. É o que faz o Claude soar como você.
- **Projetos**: o que você está fazendo agora, cada um com contexto e onde parou.
- **Decisões**: as escolhas que você já fechou e o porquê. Assim você não reabre a mesma discussão toda semana.
- **Preferências**: o que você usa, como usa, o que evita. Seu setup e seu jeito.
- **Conhecimento**: o que você aprende e quer guardar: referências, ideias, o que funcionou.
- **Aprendizados**: os erros que o Claude cometeu com você e como corrigir. Assim ele não repete.

A mesma estrutura serve pra todo mundo, e cada pessoa preenche com a própria vida. Quem cria conteúdo coloca o tom em "Sobre mim" e as pautas em "Conhecimento". Quem atende cliente coloca cada cliente em "Projetos". Quem programa coloca as ferramentas em "Preferências".

Você precisa de: Claude Code aberto, Obsidian (gratuito, a gente instala no Passo 2) e seu histórico de conversas já exportado. No Windows, o Claude Code também pede o Git instalado (git-scm.com), senão ele nem abre.

Sobre o histórico exportado: é de onde sai quase tudo que vai pro seu cofre. Tudo que você já conversou com a IA tem quem você é, o que você faz, como você fala e o que você já decidiu. Por isso o pedido é dos dois lados:

- **No Claude:** Configurações, Privacidade, Exportar dados.
- **No ChatGPT:** Configurações, Controles de dados, Exportar dados.

Os dois te mandam o arquivo por e-mail, e ele demora um pouco pra chegar. Peça com antecedência. Quanto mais histórico você tiver, mais o cofre já nasce com a sua cara. Se você só usa um dos dois, tudo bem, dá pra montar do mesmo jeito.

---

## PASSO 1 · Seu histórico de conversas
*Claude lê os exports, mostra o que entendeu e a pessoa corrige*

A pessoa já exportou os dados dela antes de começar, do Claude e do ChatGPT. Esses arquivos mostram quem ela é, o que ela faz e o que ela já conversou. Comece por eles.

**Claude abre assim:** "Antes de montar seu segundo cérebro, quero te conhecer, e o seu histórico já tem tudo que eu preciso. Você tem o export do Claude ou do ChatGPT aí no computador? Me aponta onde está, os dois se você tiver. Os arquivos continuam aí com você, e eu leio só o que preciso pra montar o cofre."

Se ela não tiver export nenhum, siga pelo fim deste passo.

→ Espere a pessoa apontar os arquivos. Os dois costumam vir em .zip, com um `conversations.json` dentro. No export do ChatGPT também vem um `chat.html`, que é a versão pra ler no navegador, e o `conversations.json` é o melhor pra você.

**O que o Claude faz com os exports:**

- Lê por partes. Os arquivos são grandes, então busque os temas que se repetem, os projetos citados, as ferramentas usadas, o jeito da pessoa falar e as decisões que aparecem. Se tiver os dois exports, comece pelo mais recente e depois complete com o mais antigo.
- Organiza o que achou nas seis pastas: quem ela é (Sobre mim), o que ela faz (Projetos), o que ela já decidiu (Decisões), o que ela usa (Preferências), o que ela estuda (Conhecimento) e o que ela já corrigiu no Claude mais de uma vez (Aprendizados).

**Você propõe, ela corrige.** Não devolva pergunta aberta pra pessoa. Você acabou de ler o histórico dela, então entregue pronto, e deixe pra ela só o trabalho de corrigir. Monte e mostre:

- **Quem ela é**, em duas ou três linhas.
- **Como ela fala**, com exemplo do jeito dela: as palavras que ela repete, se ela prefere texto curto, o que ela costuma corrigir. Citar uma frase real dela vale mais que descrever.
- **Os projetos** que aparecem agora, um por linha, com o status que dá pra deduzir.
- **As decisões** que ela já repetiu mais de uma vez.
- **As ferramentas** que ela usa.

Feche assim: "Foi isso que eu entendi de você lendo o seu histórico. O que aqui está errado, ou o que ficou faltando?"

Se algo não apareceu no histórico, diga o que faltou em vez de perguntar solto. Por exemplo: "sobre projeto, o que eu achei é do mês passado pra trás. Tem algo de agora que eu deveria saber?"

**PARE AQUI:** depois da correção dela, pergunte "Posso montar o cofre com isso?" Só avance com o "ok".

**Se a pessoa estiver sem export nenhum**, aí sim a conversa é o único material que existe. Faça as perguntas, poucas por vez, e vá montando junto com ela: quem é você, o que está tocando agora, pra que você usa a IA, como você gosta que eu fale, o que você cansou de repetir, que ferramentas você usa. Diga que, quando o export chegar, é só avisar que você enriquece o cofre com o que vier de novo.

---

## PASSO 2 · Baixar e abrir o Obsidian
*Pessoa faz, Claude orienta*

**Claude conduz assim:** "Agora vamos instalar o Obsidian, que é o programa onde as suas notas vão ficar. É gratuito, e ele vai te pedir pra criar um cofre. Vou te passar em partes, e você me dá um ok a cada uma, tá?"

**O que é um cofre, explicado direito.** Essa é a primeira pergunta que aparece de verdade, então explique antes dela perguntar, e explique de novo com calma se ela perguntar:

> "Cofre é o nome que o Obsidian dá pra uma pasta de notas no seu computador. É uma pasta igual a qualquer outra, igual à pasta onde você guarda suas fotos. As notas dentro dela são arquivos de texto simples, que abrem em qualquer programa.
>
> O Obsidian é só o programa que mostra essa pasta de um jeito bonito, com busca e com as notas ligadas entre si.
>
> Duas coisas que isso quer dizer: tudo fica no seu computador, nada sobe pra internet. E se um dia você desinstalar o Obsidian, suas notas continuam lá, porque elas nunca foram dele, sempre foram suas."

Se ela quiser ver, convide: "quer abrir a pasta no seu computador pra ver os arquivos lá dentro? Eu te digo o caminho."

**Se a pessoa travar em alguma tela**, peça pra ela te contar o que está aparecendo, com as palavras dela, e resolva por ali. O Obsidian abre em inglês e faz algumas perguntas no primeiro uso, então isso acontece. Não mande ela procurar sozinha.

**Parte 1 · Baixar:** ofereça abrir a página pra ela, em vez de só mandar o endereço. "Quer que eu já abra a página do Obsidian aqui pra você? Aí é só clicar em Download e instalar. Se preferir abrir você, o endereço é obsidian.md."
→ Se ela aceitar, abra o site no navegador dela pelo seu terminal: no Windows, `start https://obsidian.md`, e no Mac, `open https://obsidian.md`. Diga que o botão Download já vem certo pro sistema dela.
→ Espere o ok de que instalou.

**Parte 2 · Criar o cofre:** "Abre o Obsidian e clica em Create new vault (criar novo cofre). No nome, escreve `segundo-cerebro`, tudo junto, sem espaço e sem acento, que é o jeito mais simples de digitar depois. Salva na sua pasta Documentos. Cria e me dá um ok?"
→ Nome com espaço ou acento também funciona, porque você vai colocar o caminho entre aspas no Passo 6. Se a pessoa já criou de outro jeito, ou preferir outro nome, siga com o que ela escolheu e anote o nome real. O que não pode é você supor o nome depois.

**Parte 3 · Achar a pasta:** procure você, e não pergunte primeiro. Ninguém sabe de cabeça o caminho completo de uma pasta. Vasculhe os lugares prováveis (Documentos, a pasta do usuário, a Área de Trabalho, e o OneDrive no Windows), ache a pasta do cofre e confirme com ela: "Achei aqui: [caminho]. É esse o seu cofre?" Só pergunte onde ela salvou se a busca não achar nada.

**O que o Claude faz:**

1. Confirma que consegue ler e escrever na pasta do cofre. É aqui que mais dá problema, então vá com calma.
2. Lembra que o nome da pasta no disco é `Documents`, mesmo quando aparece "Documentos" pra pessoa.
   - Windows: costuma ser `C:/Users/NOME/Documents/segundo-cerebro`
   - Mac: costuma ser `/Users/NOME/Documents/segundo-cerebro`
3. **Confere se o cofre caiu numa pasta sincronizada.** Se o caminho tiver `OneDrive` (comum no Windows 11) ou se a pasta Documentos estiver no iCloud (Mac), avise a pessoa. O OneDrive e o iCloud mexendo nos mesmos arquivos que o Obsidian podem gerar conflito e fazer nota sumir. Sugira mover o cofre pra uma pasta fora da sincronização, por exemplo `C:/Users/NOME/segundo-cerebro` ou `/Users/NOME/segundo-cerebro`, e reabrir essa pasta no Obsidian (Open folder as vault).
   Se a pessoa preferir deixar onde está, tudo bem, dá pra seguir. Nesse caso combine duas coisas com ela: usar o cofre em um computador de cada vez, e esperar o OneDrive ou o iCloud terminar de sincronizar antes de desligar. O risco fica menor e o guia continua.
4. Guarda o caminho final. Ele vai ser usado no Passo 6.
5. Avisa sobre os pedidos de permissão. Até o Passo 6, o Claude Code pede autorização pra criar cada arquivo fora da pasta onde ele foi aberto. Diga isso antes de acontecer: "nos próximos passos vai aparecer um pedido de permissão pra eu criar os arquivos. Pode aprovar, é o seu cofre. A partir do Passo 6 isso para." Se a pessoa preferir, ela pode fechar o Claude Code e abrir de novo já dentro da pasta do cofre, e aí os pedidos não aparecem.

**PARE AQUI:** só vá pro Passo 3 quando o cofre existir, você souber o caminho completo dele e conseguir ler e escrever ali.

---

## PASSO 3 · Criar as seis pastas
*Claude faz*

**Claude avisa antes:** "Beleza, agora eu monto a estrutura pra você. Vou criar seis pastas dentro do seu cofre."

Crie dentro do cofre:

```
Sobre mim/
Projetos/
Decisões/
Preferências/
Conhecimento/
Aprendizados/
```

Os nomes são em português e sem número na frente, pra continuarem fazendo sentido quando o cofre crescer. Aqui o acento pode, e se a pessoa estranhar, explique: a sugestão de nome simples valia só pro nome do cofre, que é o que entra no caminho do Passo 6.

Depois: "Pronto, criei as seis pastas. Elas ainda estão vazias, é normal. Nos próximos passos eu preencho com as suas coisas."

**PARE AQUI:** peça pra pessoa olhar as pastas no Obsidian e dar o ok. Ver as pastas aparecendo mostra que está funcionando.

Se ela disser que não apareceu nada, fique tranquilo: pasta vazia às vezes demora a aparecer no Obsidian, ou nem aparece até ter alguma nota dentro. Explique isso e siga. No Passo 5, quando as notas entrarem, tudo aparece.

---

## PASSO 4 · Escrever o índice mestre
*Claude faz, com o contexto da pessoa*

O índice mestre é o arquivo principal. É curto, e o Claude lê em toda tarefa. Preencha com o que você extraiu do histórico e ela confirmou no Passo 1. O modelo abaixo é a forma, e o conteúdo vem da pessoa.

Crie `00-indice-mestre.md` na raiz do cofre:

```markdown
# Segundo Cérebro · Índice Mestre
atualizado: [data de hoje]

## Sobre mim
[quem a pessoa é, em duas linhas, do jeito que ela contou]
Como falar comigo: [o tom que ela pediu]

## Projetos agora
- [projeto 1]: [uma linha de status]
- [projeto 2]: [uma linha de status]

## Decisões que já valem
- [decisão que ela cansou de repetir]

## Ferramentas
[as ferramentas que ela usa]

## PROTOCOLO (vale em toda tarefa)
- NADA AQUI É LEI. Tudo é preferência com data. Se eu mudar de ideia, vale o mais novo. Na dúvida, me pergunte.
- ANTES: leia este índice e as pastas relevantes, e aplique o que já sabe sobre mim.
- DEPOIS: registre o que for novo na pasta certa. Atualize a nota que já existe em vez de criar outra do mesmo assunto.
- ESTE COFRE É A ÚNICA MEMÓRIA. Registre aqui, e não na memória interna do Claude Code.
- NOTAS COMPLETAS. Só este índice é curto. Nas notas, guarde tudo, sem resumir o que eu contei.
- TODA NOTA TEM DATA no topo. Quando algo mudar, corrija e escreva a data da mudança.
- NADA É APAGADO. O que sair de uma nota vai pra uma pasta `_quarentena`, criada na hora, e quem apaga de verdade sou eu.
- Errou comigo e eu corrigi? Registre em Aprendizados.

Pastas: Sobre mim, Projetos, Decisões, Preferências, Conhecimento, Aprendizados.
```

**O índice é curto, as notas são completas.** Esse arquivo é lido em toda tarefa, então fica só o resumo, com no máximo umas 40 linhas. O detalhe vai pras notas das pastas, e lá vale guardar tudo, sem resumir. Quando o índice crescer demais, leve o detalhe pra nota certa e deixe só uma linha apontando pra ela.

**PARE AQUI:** mostre o índice pronto e pergunte "Ficou com a sua cara? Quer mudar alguma coisa?" Ajuste e siga.

---

## PASSO 5 · A primeira nota de cada pasta
*Claude faz, com o contexto da pessoa*

Pasta vazia dá sensação de coisa pela metade. Escreva uma primeira nota em cada uma, com o que já sabe.

**Use o material inteiro do Passo 1, e não o resumo.** Você acabou de ler o histórico da pessoa, e essa é a hora de descarregar o que achou, enquanto ela ainda está do lado pra corrigir. O índice é o único arquivo curto do cofre. Aqui, quanto mais completo, melhor, porque é isso que evita ela ter que contar a própria história de novo lá na frente.

Toda nota começa com uma linha de data, no formato `atualizado: DD/MM/AAAA`, com a data de hoje.

- **Sobre mim / quem-sou.md**: é a nota mais importante do cofre, então capriche nela. Quem a pessoa é e o que ela faz. Como ela escreve, com exemplo real: as palavras que ela repete, o tamanho de frase que ela usa, o que ela sempre corrige quando o Claude escreve por ela. O que ela detesta em texto. E como ela quer que você fale com ela, em resposta e em texto que você escreve no nome dela.
- **Projetos / uma nota por projeto**: nome, o que é, status e onde parou.
- **Decisões / decisoes.md**: o que ela cansou de repetir, com o porquê ao lado.
- **Preferências / ferramentas-e-jeito.md**: as ferramentas e o jeito que ela gosta que as coisas sejam feitas.
- **Conhecimento / ideias.md**: pode começar quase vazia, com um lembrete do que entra aqui.
- **Aprendizados / erros-do-claude.md**: as correções que aparecem repetidas no histórico, se houver. Se não houver, deixe um lembrete do que entra aqui.

**Tom:** escreva na voz da pessoa, e não na voz de manual. Frases curtas, do jeito que ela falou. O cofre é dela.

**PARE AQUI:** peça pra pessoa ver as notas no Obsidian e ajustar o que quiser.

---

## PASSO 6 · Ligar o hook
*Claude faz, pessoa reinicia*

Até aqui o cofre existe, mas o Claude ainda não lê ele sozinho. O hook faz o Claude Code ler o índice no começo de toda mensagem, de forma automática, em qualquer pasta onde a pessoa abrir o Claude.

**Claude explica antes:** "Agora vem a parte que deixa tudo automático. Vou ligar uma coisa chamada hook, que faz eu ler o seu índice sozinho toda vez que você me pedir algo. Eu edito o arquivo de configuração, e você só reinicia o Claude Code no final."

**O que o Claude faz, nesta ordem:**

1. Abre o arquivo de configuração do Claude Code. No Windows ele fica em `C:/Users/NOME/.claude/settings.json`, e no Mac em `/Users/NOME/.claude/settings.json`. Se ele já existir, **salva uma cópia antes**, com o nome `settings.json.bak`, e preserva tudo o que já tem dentro. Se não existir, cria.
2. Acrescenta o bloco abaixo, trocando `CAMINHO-DO-COFRE` pelo caminho completo guardado no Passo 2. Use barra normal `/` mesmo no Windows (exemplo: `C:/Users/ana/Documents/segundo-cerebro`).

```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "echo \"RAIZ DO COFRE (leia e registre aqui em qualquer conversa): CAMINHO-DO-COFRE\"; echo; cat \"CAMINHO-DO-COFRE/00-indice-mestre.md\""
          }
        ]
      }
    ]
  },
  "permissions": {
    "additionalDirectories": [
      "CAMINHO-DO-COFRE"
    ]
  }
}
```

Por que cada parte existe:

- **A linha "RAIZ DO COFRE"** diz ao Claude onde o cofre está. Sem ela, quando a pessoa abre o Claude em outra pasta, ele lê o índice mas não encontra as notas.
- **O `cat`** entrega o índice pro Claude em toda mensagem.
- **O `additionalDirectories`** libera o Claude pra ler e escrever no cofre de qualquer projeto, sem ficar pedindo permissão toda hora. É isso que faz o "DEPOIS" do protocolo funcionar.

3. Se já existirem `hooks` ou `permissions` no arquivo, junte com o que já está lá, com cuidado nas vírgulas e chaves. Nunca apague um hook que já existia. Se o arquivo quebrar, volte a cópia `settings.json.bak` por cima e comece de novo.
4. Valida que o JSON ficou correto.
5. **Roda o comando do hook no terminal** (o mesmo texto do `command`) e confere que o índice aparece. No Windows, o Claude Code roda o hook pelo Git Bash, então teste por ele. Se der erro, corrija o caminho antes de seguir.

**Claude pede o reinício, e prepara a pessoa pro que vem:** "Pronto, liguei o hook. Agora você pode fechar o Claude Code por completo e abrir de novo? Se estiver no app, fecha o app inteiro. Uma coisa antes: quando você reabrir, eu não vou lembrar dessa nossa conversa. E tudo bem, porque eu vou saber quem você é pelo cofre. É exatamente isso que a gente vai testar. Quando reabrir, me dá um ok."

**PARE AQUI:** espere a pessoa reiniciar de verdade. O teste do Passo 7 só funciona depois do reinício.

---

## PASSO 7 · Testar juntos
*Claude + pessoa*

O índice chega pro Claude por trás, como contexto. Ele não aparece escrito na conversa. Então o teste é perguntar e ver se o Claude sabe.

**Claude propõe:** "Vamos testar? Aqui mesmo, nessa conversa que você abriu depois de reiniciar, me pergunta: 'o que você sabe sobre mim e sobre os meus projetos?'"

**Confirma que funcionou:** a resposta traz o que está no índice, com os projetos, o tom e as decisões dela. Se trouxe: "Viu? Seu segundo cérebro está funcionando. De agora em diante eu já te conheço em toda conversa aqui no Claude Code."

Pra conferir também a escrita: peça pra pessoa contar algo novo ("comecei um projeto X") e registre na pasta Projetos. Depois peça pra ela abrir o Obsidian e ver a nota nova.

**O teste que mostra o valor de verdade:** convide a pessoa a abrir o Claude Code em outra pasta qualquer do computador dela, de um trabalho que não tem nada a ver com o cofre, e perguntar de novo "o que você sabe sobre mim?". Se ele continuar sabendo, o cofre está valendo em toda conversa, e não só dentro da pasta dele. É pra isso que serve a linha da raiz e o `additionalDirectories` do Passo 6.

Se não funcionar, confira nesta ordem:

1. A pessoa reiniciou o Claude Code de verdade? Peça de novo.
2. O JSON do settings.json está correto? Corrija vírgula ou chave errada.
3. Rode o comando do hook no terminal. Se der erro, o caminho está errado. Ajuste no `command` e no `additionalDirectories`.
4. O caminho no `command` é exatamente o da pasta que existe no computador, com as aspas nos dois lados? Confira letra por letra, inclusive espaço e acento.
5. No Windows: o Git está instalado? O Claude Code usa o Git Bash pra rodar o hook. Se não estiver, instale em git-scm.com, com as opções que já vêm marcadas, e reinicie o Claude Code.

**PARE AQUI:** só siga quando o teste passar. Esse é o momento em que a pessoa precisa ver funcionando.

---

## PASSO 8 · Manter o cofre atualizado
*Claude explica*

O cofre só vale se continuar recebendo coisa nova. É aqui que esse tipo de sistema costuma ser abandonado, então ensine o hábito antes de encerrar.

**Claude explica:** "Seu cofre está montado. Pra ele ficar cada vez melhor: sempre que a gente decidir algo importante, ou você me contar algo novo sobre você ou seus projetos, eu registro na pasta certa. De vez em quando, você me lembra: 'guarda isso no cofre'."

Duas formas de alimentar:

- **O Claude registra sozinho** quando algo relevante aparece na conversa (o "DEPOIS" do protocolo).
- **Você pede:** "guarda isso no meu cofre" ou "atualiza meu projeto X".

**O que o cofre te devolve.** Mostre isso pra pessoa, porque é o que faz ela querer manter. Agora dá pra pedir coisas que só funcionam porque o cofre existe:

- "escreve isso no meu tom"
- "o que eu decidi sobre X mesmo?"
- "me atualiza onde eu parei no projeto Y"
- "antes de começar, lê o que você já sabe sobre mim"

Convide ela a testar um desses agora mesmo, com um assunto real dela.

**E o cofre é dela, de verdade.** Diga com todas as letras: se você registrar alguma coisa que ela não gostou, ou escrever de um jeito que não é o dela, ela abre a nota no Obsidian e corrige na mão, quando quiser. São arquivos de texto simples, no computador dela, que funcionam sem você e sem programa nenhum especial.

**A revisão da semana:** num dia que a pessoa escolher, abrir o Claude e perguntar "o que mudou essa semana que vale guardar no cofre?". É isso que mantém o segundo cérebro atualizado.

Os cuidados que mantêm o cofre organizado:

- **Índice curto, notas completas.** O detalhe vai pras notas, e lá vale guardar tudo.
- **Uma nota por assunto.** Quando o assunto já tem nota, atualize ela em vez de criar outra.
- **Pasta nova só quando precisar.** Antes de criar, procure onde a nota se encaixa nas pastas que já existem.
- **Data em tudo.** Quando você mudar de ideia, a nota ganha a data nova e o histórico continua lá.
- **Nada some.** Quando alguma coisa sair de uma nota, ela vai pra uma pasta chamada `_quarentena`, que o Claude cria na hora. Quem apaga de verdade é você.

---

## PASSO 9 · Deixar a alimentação do cofre automática
*Claude faz, a pessoa escolhe o dia*

O Passo 1 foi feito uma vez, com o histórico que existia até aqui. Só que a pessoa continua conversando com a IA todo dia, e daqui a um mês tem material novo que o cofre não conhece. Esse passo transforma o Passo 1 num comando que ela dispara quando quiser.

**Claude propõe assim:** "Quer que eu deixe isso automático? A ideia é: uma vez por mês você exporta seu histórico de novo, e aí é só me dizer uma palavra. Eu leio o que é novo desde a última vez e atualizo o cofre sozinho, sem a gente refazer tudo isso."

**O que o Claude faz:**

1. Cria o comando. Salve um arquivo em `C:/Users/NOME/.claude/commands/atualiza-cofre.md` (no Mac, `/Users/NOME/.claude/commands/atualiza-cofre.md`), com o conteúdo abaixo, trocando `CAMINHO-DO-COFRE` pelo caminho real. A partir daí, a pessoa digita `/atualiza-cofre` no Claude Code e tudo acontece.

```markdown
Atualize meu segundo cérebro com o histórico novo.

1. Pergunte onde está o export mais recente, se eu ainda não tiver dito.
2. Descubra desde quando olhar: procure a data da última atualização no
   00-indice-mestre.md do cofre (CAMINHO-DO-COFRE). Se o índice não tiver
   data, use a data da nota mais recente do cofre, e me diga qual data você
   escolheu antes de seguir. Leia só o que é mais novo que ela.
3. Filtre por data ANTES de ler conteúdo: varra os arquivos do export e
   separe só as conversas com data posterior à do passo 2. É isso que deixa
   rápido, mesmo com export grande.
4. Separe o que aparece de novo: projeto que começou, decisão que eu tomei,
   preferência que eu repeti, ferramenta que entrou, erro que eu te corrigi.
5. Antes de escrever, me mostre o que você encontrou e o que pretende mudar
   em cada nota. Espere meu ok.
6. Depois do ok: atualize as notas que já existem em vez de criar novas,
   escreva a data da mudança, e mantenha o índice curto.
7. No fim, me diga em poucas linhas o que entrou de novo no cofre.
```

2. Explica pra pessoa o que continua sendo dela: pedir a exportação. Nem o Claude nem o ChatGPT mandam o histórico sozinhos, então esse pedido é manual, nos mesmos dois caminhos do começo do guia (Claude: Configurações, Privacidade, Exportar dados. ChatGPT: Configurações, Controles de dados, Exportar dados).

3. Combina o dia. Pergunte: "que dia do mês você quer fazer isso? Todo dia 1º, ou um dia que já seja de organização pra você?" Convide ela a criar um lembrete no celular nesse dia, com duas linhas: pedir o export, e depois rodar `/atualiza-cofre`.

4. Se a pessoa usa o Claude Code com tarefas agendadas, ofereça deixar o lembrete agendado ali também. Se ela não usa, o lembrete do celular resolve, e não complique.

**PARE AQUI:** mostre o comando criado e convide ela a digitar `/atualiza-cofre` uma vez agora, pra ver ele existindo. Como o export é o mesmo de hoje, ele vai dizer que não tem novidade, e isso já prova que funciona.

**Fecho:** resuma o que construíram e convide: "Agora, toda vez que você abrir o Claude Code, eu já sei quem você é e o que você está fazendo. E uma vez por mês, com um comando, eu aprendo o que aconteceu desde a última vez. Testa essa semana e me conta como foi?"

---

@moniquetecnologia · tecnologia na prática. resultados na vida.
