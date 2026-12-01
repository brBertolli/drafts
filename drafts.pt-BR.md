# Rascunhos

[English](drafts.md) | **Português**

Guia para criar, comparar e aprovar versões de uma página antes de mudar o projeto. Ele
define como guardar os rascunhos, mantê-los isolados, configurá-los e levar ao projeto só o
que foi aprovado. Não depende de linguagem, framework ou identidade visual.

Para ver o resultado, abra o [exemplo funcional](example/drafts.pt-BR.html) no navegador. Ele
não precisa de instalação nem de internet.

## Como usar este guia

1. Copie para a documentação do projeto, em uma mesma pasta, este guia, a pasta `example/`
   e o arquivo `LICENSE`. Assim, os links do exemplo e as imagens continuam funcionando.
   Se copiar só um idioma, remova o link para o outro no topo do guia.
2. Siga as etapas de [Como adaptar a um projeto](#como-adaptar-a-um-projeto).
3. Registre as escolhas do projeto em outro arquivo e mantenha este guia genérico.

Cada regra tem um destes níveis:

- **Obrigatório:** faz parte dos rascunhos em todos os projetos.
- **Recomendado:** é o padrão. O projeto pode mudar, desde que registre o motivo.
- **Opcional:** depende das necessidades do projeto.

Se um trecho não indicar o nível, a regra é **obrigatória**.

## Visão geral

Um rascunho é uma cópia local e isolada de uma página, ou uma página nova que ainda não
existe no projeto. Ele usa dados fictícios e permite comparar estruturas, conteúdos e
versões visuais sem mudar o sistema oficial.

| Parte | O que faz |
|---|---|
| **Lista** | Mostra todos os rascunhos da máquina, organizados em pastas |
| **Rascunho** | Mostra a página em um iframe, separada do sistema oficial |
| **Menu de configuração** | Muda dispositivo, tema, layout, dados e variação, na lateral esquerda |
| **Ferramenta** | Cria, verifica, compara, aplica e apaga, sempre pedindo confirmação quando necessário |

![Rascunho com o menu de configuração aberto em cima, à esquerda, e o DevTools recolhido embaixo, à direita](example/images/pt-BR/03-draft.png)

As regras mais importantes são:

1. Cada página tem **um só rascunho**. As versões dela ficam nas variações.
2. O rascunho usa **só cópias locais**, nunca arquivos oficiais.
3. O rascunho usa **só dados fictícios** e não acessa o sistema.
4. Os rascunhos ficam **só na máquina do desenvolvedor**. Nunca entram no Git, em um build
   ou em um servidor. A única exceção é o [uso de IA na nuvem](#ia-na-nuvem), com limites.
5. Os rascunhos só podem ser acessados **no ambiente local e na própria máquina**.
6. O projeto só recebe **o que foi aprovado**, depois de uma prévia e de uma confirmação.

## Pastas e arquivos

```text
drafts/
├── _index.json         grupos, rascunhos de cada grupo e ordem
├── _shared/
│   ├── clone/          cópias usadas por mais de um rascunho
│   └── .base/          originais dessas cópias
└── pedidos/
    ├── meta.json       título, rota, descrição, data e etiqueta
    ├── draft.tsx       monta a página e suas opções
    ├── clone/          cópias usadas só por este rascunho
    ├── .base/          originais dessas cópias
    ├── data/           opções de Dados
    └── variations/     versões da página
```

Nomes e extensões podem variar conforme a tecnologia. `.base/`, `data/` e `variations/` só
existem quando necessário.

| Regra | Nível |
|---|---|
| Cada rascunho tem a própria pasta | Obrigatório |
| Todos os rascunhos ficam no mesmo nível, e os grupos existem só no índice | Obrigatório |
| As cópias em `clone/` usam o mesmo caminho do arquivo oficial | Obrigatório |
| `.base/` guarda o original como era quando foi copiado; só a ferramenta usa essa pasta, e ninguém a edita | Obrigatório |
| As cópias compartilhadas ficam só em `_shared/` | Obrigatório |
| Um rascunho não usa a pasta de outro, e `_shared/` não usa arquivos de nenhum rascunho | Obrigatório |
| Links simbólicos não são permitidos | Obrigatório |
| Nomes que começam com `_` são reservados, e nenhum rascunho pode usá-los | Obrigatório |
| Mudar o título ou o grupo não muda o nome nem o lugar da pasta | Obrigatório |

Por exemplo, `clone/pages/pedidos.tsx` é a cópia de `pages/pedidos.tsx`, e
`.base/pages/pedidos.tsx` é o original daquele momento.

Um arquivo novo que pode ir para o projeto fica em `clone/`, no caminho planejado e sem
`.base/`. Arquivos usados só para testar ideias ficam em `variations/`.

### meta.json

```json
{
  "title": "Pedidos",
  "route": "/pedidos",
  "description": "Compare a lista atual com uma versão em cartões.",
  "date": "2026-11-27",
  "status": "in-review",
  "set": "orders"
}
```

`route` pode ser oficial ou planejada e fica vazia quando a página não tem rota. `status` é
uma das [etiquetas](#etiquetas). `set` é **opcional** e identifica páginas relacionadas que
mantêm as mesmas escolhas no menu.

### Índice

O `_index.json` é o único arquivo que define os grupos e a ordem da lista:

```json
{
  "groups": [
    {
      "name": "Público",
      "drafts": ["pagina-inicial", "sobre"],
      "groups": [
        { "name": "Conta", "drafts": ["entrar", "criar-conta"], "groups": [] }
      ]
    },
    { "name": "Administração", "drafts": ["admin-produtos"], "groups": [] }
  ],
  "root": ["pagina-de-erro"]
}
```

`drafts` e `root` usam o nome da pasta de cada rascunho. Os grupos podem seguir rotas,
subrotas ou áreas do sistema, como pública e administração. São no máximo **3 níveis**.

| Situação | Resultado |
|---|---|
| O rascunho não está no índice | Aparece no fim da raiz. Nenhum rascunho fica escondido |
| O índice cita um rascunho que não existe | A lista mostra um aviso e permite remover a entrada |
| A ordem da raiz muda ou um rascunho é levado para lá | A ferramenta salva a ordem mostrada, incluindo os rascunhos que estavam fora do índice |
| O índice tem um erro | A ferramenta não o substitui. Todos os rascunhos aparecem na raiz, com um aviso. Mudanças na organização e exclusões ficam bloqueadas até o arquivo ser corrigido |

## Isolamento

### O que o rascunho pode usar

| Arquivo | Pode usar? |
|---|---|
| Arquivos da própria pasta, exceto `.base/` | Sim |
| Cópias em `_shared/clone/` | Sim |
| Bibliotecas externas que o projeto já instalou, como React | Sim |
| Uma biblioteca instalada só para o rascunho | Não, porque isso muda arquivos versionados |
| Um pacote com código do projeto, mesmo em `node_modules` | Não. Ele conta como oficial |
| Componentes, layouts, funções, tipos, estilos, cores, fontes, imagens, configurações e rotas oficiais | Só com uma cópia |
| Arquivos de outro rascunho | Não |

A ferramenta procura cada cópia nesta ordem:

1. No `clone/` do próprio rascunho.
2. Em `_shared/clone/`.
3. Se não encontrar, **mostra um erro**. Ela nunca usa o arquivo oficial.

Um arquivo de `_shared/` só procura em `_shared/`. Se um rascunho precisar de uma versão
diferente, ele usa a própria cópia.

### Página separada

Copiar os componentes não basta. Se o rascunho abrir dentro do sistema, os estilos e a
estrutura oficiais ainda podem mudá-lo.

| Regra | Nível |
|---|---|
| A página do rascunho não carrega a estrutura nem os estilos do sistema | Obrigatório |
| A ferramenta abre o `draft.tsx` e informa as opções escolhidas | Obrigatório |
| O rascunho não importa nada da ferramenta, e ela não coloca componentes oficiais nele | Obrigatório |
| O rascunho abre em um iframe, tanto no computador quanto no celular, e o menu fica fora dele | Obrigatório |
| A ferramenta e o rascunho só trocam [mensagens conhecidas](#mensagens-entre-a-ferramenta-e-o-rascunho) e conferem de onde elas vieram | Obrigatório |
| Se a tecnologia permitir, o iframe usa `sandbox="allow-scripts"`, sem `allow-same-origin` | Recomendado |

Sem `allow-same-origin`, o rascunho não acessa a página da ferramenta, os cookies nem os
dados salvos no navegador. Não use `allow-scripts` e `allow-same-origin` juntos quando o
iframe e a ferramenta tiverem a mesma origem: a página do iframe poderia remover o
`sandbox`. Se a tecnologia exigir a mesma origem, não conte com o `sandbox` e aplique todos
os outros bloqueios deste guia.

> [!IMPORTANT]
> Essas regras evitam acessos acidentais, mas não são uma proteção completa contra código
> malicioso. Não use código desconhecido em rascunhos.

### Verificações

São duas verificações, porque a primeira pode não perceber um caminho montado pelo código:

1. **Antes de abrir:** a ferramenta verifica importações, estilos, imagens, fontes e links
   simbólicos.
2. **Ao carregar:** ela recusa qualquer arquivo fora do rascunho, de `_shared/` e das
   bibliotecas permitidas. Também recusa `.base/`.

Se algo for bloqueado, o rascunho **não abre**. A tela mostra o arquivo que fez o pedido, o
que ele tentou usar e como resolver.

![Tela que explica qual arquivo foi bloqueado e como resolver](example/images/pt-BR/09-blocked.png)

## Dados e acesso ao sistema

| Regra | Nível |
|---|---|
| Os dados são fictícios. Dados de clientes ou usuários, senhas, tokens e chaves são proibidos | Obrigatório |
| O servidor confere o acesso, mas só envia à página os dados e arquivos do rascunho | Obrigatório |
| Dados do usuário logado nunca chegam ao rascunho, nem antes de a página aparecer | Obrigatório |
| As leituras usam só `data/`. Se faltar uma resposta, o pedido é bloqueado e um aviso mostra o que falta | Obrigatório |
| Ações como salvar, excluir ou pagar são simuladas, mostram um aviso discreto e somem ao recarregar | Obrigatório |
| Um link abre o rascunho da outra página. Se ele não existir ou o link for externo, aparece um aviso | Obrigatório |
| Só os links do DevTools e da ferramenta de rascunhos podem sair do rascunho | Obrigatório |
| Cookies e dados salvos pela página são separados e temporários. As escolhas do menu ficam salvas à parte | Obrigatório |
| Imagens e fontes vêm de cópias locais | Obrigatório |
| Serviços externos, como chat, pagamento e estatísticas, não carregam | Obrigatório |
| Câmera, microfone, localização e notificações são simulados | Obrigatório |
| Só é possível baixar arquivos gerados pela própria página com dados fictícios | Obrigatório |

Os dados podem vir de um banco de teste temporário que só tenha dados fictícios. Gerar dados
nunca apaga nem substitui um rascunho.

### Bloqueio por padrão

Só funciona o que for permitido. Use duas camadas:

1. **Simulação:** responde às ações e mostra os avisos. Ela cobre pedidos, formulários,
   links, mudanças de página pelo código, novas janelas, cookies, dados salvos e downloads.
2. **Política de segurança (CSP):** o navegador bloqueia conexões que escaparem da
   simulação. Outras regras da CSP controlam scripts, estilos, imagens e fontes.

| Regra da CSP | O que bloqueia |
|---|---|
| [`connect-src`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/connect-src) | Conexões por `fetch`, XHR, WebSocket, EventSource e `sendBeacon` |
| [`form-action 'none'`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/form-action) | Envio de formulários. Precisa ser definida à parte, porque não usa o valor de `default-src` |

Essas duas regras da CSP **não controlam links, cookies nem dados salvos no navegador**. Esses
casos precisam dos bloqueios da simulação.

Se o servidor de desenvolvimento precisar atualizar a tela quando um arquivo muda, permita
só o endereço exato usado para isso. Essa exceção não pode dar acesso ao sistema.

## Onde os rascunhos ficam e quem pode acessá-los

Estas condições são **obrigatórias** e valem juntas:

1. O projeto está no ambiente local.
2. O acesso vem da própria máquina.
3. O usuário está autenticado, **se o projeto tiver login**.

| Situação | Lista e rascunhos |
|---|---|
| Ambiente local, na própria máquina, com usuário autenticado ou em um projeto sem login | Abrem |
| Projeto com login, sem usuário autenticado | Não abrem |
| Túnel, rede local ou outro aparelho | Não abrem |
| Homologação, produção ou qualquer outro ambiente | Não abrem, nem para quem tem permissão |

Uma configuração como `APP_ENV=local` **não basta**. Um túnel, como o ngrok, pode deixar o
ambiente local acessível pela internet.

| Regra | Nível |
|---|---|
| O servidor confere as três condições em todas as rotas e em todos os arquivos dos rascunhos | Obrigatório |
| Em projetos com login, qualquer usuário autenticado tem acesso, sem conferir permissões | Obrigatório |
| O servidor só aceita endereços locais permitidos, como `localhost` | Obrigatório |
| Os rascunhos usam uma porta separada da porta do sistema, que só aceita conexões da própria máquina | Obrigatório |
| Com Docker, essa porta também fica disponível só na própria máquina, por exemplo com `127.0.0.1:PORTA:PORTA` | Obrigatório |
| Essa porta nunca é usada em um túnel | Obrigatório |
| Os arquivos dos rascunhos só são entregues por essa porta, inclusive pelo servidor de desenvolvimento | Obrigatório |
| Se não der para confirmar que o acesso é local, ele é recusado | Obrigatório |
| O servidor não confia só em informações enviadas por quem acessa ou por um proxy | Obrigatório |

Em projetos com login, o servidor dos rascunhos confere a sessão com o sistema, sem receber
dados do usuário. No mesmo endereço, como `localhost`, trocar a porta **não separa os
cookies**. Por isso, o rascunho não pode ler nem mudar os cookies do sistema, e o servidor
só usa a sessão para conferir o login, sem alterar cookies.

Um celular de verdade não abre rascunhos. Use o celular simulado e, para testar em um
aparelho, aplique a versão aprovada ao projeto.

### Proteção contra publicação

| Onde | Proteção obrigatória |
|---|---|
| **Git** | A pasta inteira é ignorada. Uma trava impede commits e envios com rascunhos, mesmo adicionados à força |
| **Servidor do Git** | Uma verificação automática também reprova o código com rascunhos |
| **Build** | O código dos rascunhos não entra, e os estilos oficiais não leem a pasta deles, nem em builds feitos na máquina do desenvolvedor |
| **Outros envios** | A pasta fica fora de imagens Docker, arquivos compactados, cópias para servidores e pacotes publicados |
| **Antes de publicar** | A ferramenta verifica o pacote final, incluindo código compilado, estilos e mapas de código (source maps) |

Se a verificação final encontrar um rascunho ou não puder ser concluída, **a publicação
para**.

O `.gitignore` sozinho não protege um build feito na máquina. A verificação no servidor do
Git só acontece **depois** que o código chega lá e não desfaz o envio. Quem controla a
máquina também pode desligar as travas. Elas servem para evitar descuidos.

### Backup

O backup é **opcional**. Se existir, fica só no disco do desenvolvedor, no computador ou em
um disco externo, e nunca na nuvem. A pasta também fica fora de serviços que sincronizam
arquivos. Sem backup, uma exclusão é definitiva, porque os rascunhos não ficam no Git.

## Endereços

A lista fica em `/dev/drafts`. Cada rascunho usa esse endereço seguido da rota oficial ou
planejada:

| Página | Endereço do rascunho |
|---|---|
| `/pedidos` | `/dev/drafts/pedidos` |
| `/pedidos/1042` e `/pedidos/1043` | `/dev/drafts/pedidos/1042` e `/dev/drafts/pedidos/1043`, com o mesmo rascunho |
| `/`, na pasta `pagina-inicial` | `/dev/drafts/pagina-inicial`, porque `/dev/drafts` é a lista |
| Sem rota, na pasta `pagina-de-erro` | `/dev/drafts/pagina-de-erro` |

- Páginas com parâmetro usam o mesmo rascunho. Exemplos diferentes ficam em Dados. Abas e
  filtros também ficam no rascunho da página.
- O nome de uma pasta não pode repetir o endereço de outro rascunho.
- Se uma rota já tiver um rascunho, a ferramenta mostra qual é e não cria outro.
- Se uma mudança manual repetir a rota, a lista mostra um aviso, e os rascunhos abrem pelo
  nome da pasta até o problema ser resolvido. Se o nome de uma dessas pastas for igual à
  rota, esse endereço abre essa pasta. Se nenhum for igual, a tela pede para escolher um.

A porta dos rascunhos é diferente da porta do sistema, mas o caminho continua o mesmo.

## Lista

![Lista em árvore, com rascunhos sem grupo na raiz, depois das pastas](example/images/pt-BR/01-list.png)

| Regra | Nível |
|---|---|
| Uma rota dedicada mostra todos os rascunhos encontrados na máquina | Obrigatório |
| Pastas, subpastas e rascunhos formam uma árvore em um só bloco | Obrigatório |
| Rascunhos sem grupo ficam direto na raiz, **depois das pastas**, sem uma pasta "Sem grupo" | Obrigatório |
| Dentro de um grupo, os rascunhos aparecem antes dos subgrupos | Obrigatório |
| A lista tem busca por nome, rota e descrição, filtro por etiqueta e o botão "Novo rascunho" | Obrigatório |
| A etiqueta pode ser mudada na lista, e o ícone de ajustes edita rascunhos e grupos | Obrigatório |
| As pastas fechadas continuam assim na próxima visita | Obrigatório |
| Um grupo vazio continua na lista até ser removido | Obrigatório |
| Cada pasta mostra quantos rascunhos tem, incluindo os dos subgrupos | Recomendado |
| Cada rascunho mostra título, rota, etiqueta e data | Recomendado |
| A descrição aparece durante a busca ou o filtro | Recomendado |
| A busca ignora maiúsculas e acentos e deixa todas as pastas abertas | Recomendado |
| Depois de uma ação, o foco volta para o item usado ou para o novo rascunho | Recomendado |

Mudar a organização só altera o `_index.json`. Nenhum arquivo é movido. No celular, a data
pode ser ocultada para dar espaço ao título e à etiqueta. **(Opcional)**

![Lista em uma tela de celular](example/images/pt-BR/08-list-phone.png)

## Menu de configuração

O menu fica à esquerda e configura **só o rascunho aberto**. O DevTools, quando existir, fica
à direita e dá acesso às ferramentas. Essa separação deixa claro para que serve cada um.

| Regra | Nível |
|---|---|
| O ícone fica em cima, na lateral esquerda, e só aparece nos rascunhos | Obrigatório |
| O menu fecha quando a pessoa sai dele | Obrigatório |
| As listas de opções têm altura máxima e rolagem interna | Obrigatório |
| O menu tem sempre o mesmo tamanho; espaços cinza ocupam os lugares sem opção | Obrigatório |
| Em telas estreitas, a visualização de computador não está disponível | Obrigatório |
| O menu usa código e estilos próprios, sem depender do DevTools nem de componentes oficiais | Obrigatório |

### Posição e abertura

Estas regras são **recomendadas**:

| Característica | Padrão |
|---|---|
| Altura | O topo do ícone fica a 20% da borda superior |
| Ícone | Aba de 32 × 24 px com controles de ajuste, encostada na borda e com os cantos direitos arredondados |
| Cor | Neutra, com 50% de opacidade em repouso e totalmente visível com hover, foco ou menu aberto |
| Como abre | Com clique, toque ou teclado, mas não com o hover |
| Direção | Para a direita e para baixo, a partir do ícone |
| Largura | 224 px, ou menos se a tela for estreita |
| Altura máxima | Deixa 16 px livres na parte de baixo da tela; se não couber, o menu inteiro tem rolagem interna |
| Camada | Abaixo de modais e gavetas |
| Impressão | O menu não aparece |

A aba e o menu funcionam como uma peça só:

1. **Abertura:** o menu se estica em 320 ms, e a aba se desloca com ele em 280 ms. O
   conteúdo começa a aparecer depois de 200 ms.
2. **Fechamento:** o conteúdo some em 100 ms, e o menu se recolhe em 200 ms.
3. **Cliques acidentais:** as opções só aceitam cliques depois de 320 ms. Essa espera não
   afeta o teclado.
4. **Movimento:** a curva é `cubic-bezier(0.2, 0.8, 0.2, 1)`. A animação é desativada para
   quem prefere menos movimento.

O menu aberto pode cobrir o título ou o início do conteúdo. Essa área volta a aparecer
quando ele fecha.

### Fechamento

Fechar quando a pessoa sai do menu é **obrigatório**. Os outros comportamentos são
**recomendados**. O menu fecha quando:

- o mouse sai dele, depois de 200 ms; se o mouse voltar antes, ele continua aberto;
- a pessoa clica ou toca fora dele, inclusive dentro do rascunho;
- o foco do teclado vai para fora dele, inclusive para dentro do rascunho;
- a pessoa clica no ícone, pressiona Esc, abre o DevTools ou sai do rascunho.

Outros comportamentos:

- Clicar em uma opção não fecha o menu. As escolhas continuam valendo depois que ele fecha.
- Se a última ação foi no teclado e o foco está no menu, ele continua aberto, mesmo que o
  mouse saia. Isso evita que ele feche enquanto a pessoa digita. Se a última ação foi com o
  mouse, ele fecha quando o mouse sai.
- Guarde qual foi a última ação. Não use só `:focus-visible`: um campo de texto tem esse
  estado até quando é clicado com o mouse.
- Se Esc fechar o menu com o foco dentro dele, o foco volta para o ícone.

A página que contém o iframe não recebe cliques, teclas nem mudanças de foco feitos dentro
dele. Ela também pode não perceber que o mouse foi do menu direto para o iframe. Por isso, o
rascunho avisa a ferramenta por meio de
[mensagens](#mensagens-entre-a-ferramenta-e-o-rascunho).

### Grupos

Os grupos aparecem nesta ordem. O que cada um muda é **obrigatório**. A ordem e os controles
são **recomendados**:

| Grupo | O que muda | Controle |
|---|---|---|
| Dispositivo | Largura do rascunho: computador ou celular | Ícones |
| Tema | Tema claro ou escuro, só no rascunho | Ícones |
| Layout | Estrutura em volta, como cabeçalho e rodapé, barra lateral ou só cabeçalho | Combobox com busca |
| Dados | Conteúdo, quantidade, perfil e estados, como vazio, carregando ou com erro | Combobox com busca |
| Variações | Visual e organização do conteúdo, com os mesmos dados | Lista vertical |

Dispositivo e Tema ficam lado a lado. Cada ícone tem uma dica e um nome para leitores de
tela. **(Recomendado)** No computador, o iframe ocupa toda a área disponível. No celular
simulado, ele tem 390 px de largura. **(Recomendado)** O projeto pode acrescentar outros
grupos. **(Opcional)**

### Tamanho fixo e listas

O limite de altura, a rolagem interna e os espaços cinza são **obrigatórios**. As medidas e
os outros detalhes são **recomendados**:

- A lista de variações tem **5 espaços** de 32 px, separados por 4 px. O projeto pode usar 4,
  desde que use o mesmo número em todos os rascunhos.
- Se faltarem opções, espaços cinza completam a lista. Por exemplo, 3 variações deixam 2
  espaços cinza. Eles não recebem clique nem foco, e leitores de tela os ignoram.
- Se houver mais opções que espaços, a lista rola por dentro. Um número ao lado do nome do
  grupo mostra o total de opções.
- Quando o menu abre, a lista mostra a opção escolhida.
- Um nome longo é cortado com reticências, e a dica mostra o nome completo.
- Um grupo sem opções continua no menu. O combobox fica desativado, com o texto "Sem opções
  neste rascunho", e a lista mostra só espaços cinza.
- A lista do combobox abre por cima dos outros grupos, sem mudar o tamanho do menu. Ela
  mostra até 5 itens por vez e rola por dentro.

Com as medidas deste guia, a largura é de cerca de 224 px. A altura depende do que o projeto
usa:

| Projeto | Com uma linha de auxiliares | Sem auxiliares |
|---|---|---|
| Com DevTools | 500 px | 468 px |
| Sem DevTools, com a [linha de links](#rascunhos-e-devtools) | 544 px | 512 px |

### Combobox

![Combobox de Dados filtrando as opções durante a digitação](example/images/pt-BR/05-search.png)

Estas regras são **recomendadas**:

- A lista é filtrada a cada letra. A busca ignora maiúsculas e acentos.
- Sem resultados, aparece "Nenhuma opção encontrada", e a escolha atual não muda.
- As setas para cima e para baixo percorrem a lista, e Enter escolhe o item destacado.
- O primeiro Esc fecha só a lista. O segundo fecha o menu.
- Se a pessoa sair sem escolher, o campo volta a mostrar a opção atual.
- A lista fica dentro do menu. Não use o `<select>` do navegador: a lista dele pode abrir
  fora do menu e fazê-lo fechar durante a escolha.
- O campo usa `role="combobox"`, e a lista usa `role="listbox"`, com itens `role="option"`.
  `aria-expanded`, `aria-controls` e `aria-activedescendant` mantêm leitores de tela
  informados.
- Em telas de toque, o texto do campo tem pelo menos 16 px. Assim, alguns navegadores não
  aplicam zoom ao tocar nele.

### Telas estreitas

![Menu em uma tela estreita, com um espaço cinza no lugar do ícone de computador](example/images/pt-BR/07-phone.png)

Não oferecer a visualização de computador em telas estreitas é **obrigatório**. Os outros
detalhes são **recomendados**:

- Com menos de **768 px** de largura, a opção Computador não aparece, e o rascunho usa a
  visualização de celular.
- A regra considera a largura disponível, e não o tipo de aparelho. Por isso, ela vale para
  uma janela estreita no computador.
- Um espaço cinza ocupa o lugar do ícone, e o menu mantém o tamanho.
- A escolha anterior fica guardada. Se a largura voltar a ser suficiente, a opção reaparece
  com essa escolha.

### Auxiliares

Os auxiliares são atalhos personalizados para testar o rascunho. Eles são **opcionais**, e
cada projeto define os seus. Sem auxiliares, essa linha não aparece.

Se houver auxiliares, estas regras são **recomendadas**:

- Eles ficam em uma linha no **fim do menu**, **alinhados à direita**.
- Cada um é só um ícone de 16 px em uma área de 28 × 28 px, sem texto, borda nem fundo.
- Os ícones usam uma cor neutra e só ganham destaque com o hover ou o foco.
- Cada ícone tem uma dica e um nome para leitores de tela.
- Todos os rascunhos do projeto usam os mesmos auxiliares, para manter o tamanho do menu.

Os auxiliares nunca gravam nada no sistema. **(Obrigatório)** O exemplo tem dois, só para
ilustrar: **Emitir toast** e **Restaurar opções**.

## Como as opções funcionam

Layout, Dados e Variações são independentes. Trocar uma opção não muda as outras.

1. **Combinações:** todas as combinações permitidas funcionam. Se houver uma versão
   "Atual", ela também acompanha Layout e Dados e usa cópias, nunca arquivos oficiais.
2. **Exceções:** uma opção que não combina com as outras aparece desativada e explica o
   motivo. As exceções ficam no `draft.tsx`, junto das opções.
3. **Perfis:** ficam em Dados. Combine um perfil com outro estado só quando isso ajudar,
   como em "Administrador, sem produtos".
4. **Opção inicial:** é a primeira da lista. Se uma escolha salva não existir mais ou não
   combinar com as outras, o rascunho usa uma combinação válida.
5. **Escolhas salvas:** ficam no navegador, separadas por rascunho, incluindo Dispositivo e
   Tema. Mudar o tema do rascunho não muda a preferência do sistema.
6. **Layout compartilhado:** a escolha vale para todos os rascunhos que oferecem o mesmo
   layout.
7. **Páginas relacionadas:** rascunhos com o mesmo `set` mantêm as mesmas escolhas. Se uma
   página não tiver a opção escolhida, ela usa a própria opção inicial. **(Opcional)**
8. **Endereço:** pode abrir uma combinação com parâmetros que começam com `draft-`, como
   `?draft-data=vazio&draft-variation=cartoes`, sem mudar as escolhas salvas. Se a pessoa
   mudar uma opção no menu, só essa escolha é salva, e o parâmetro dela sai do endereço.

![Rascunho com barra lateral no tema escuro e uma variação desativada](example/images/pt-BR/04-sidebar-dark.png)

Crie só as opções que ajudam a decidir algo. Por exemplo, 3 layouts, 4 conjuntos de dados e
3 variações formam 36 combinações. Os testes automáticos abrem todas as combinações
permitidas, e as principais são conferidas visualmente.

## Mensagens entre a ferramenta e o rascunho

A ferramenta inclui na página um carregador, separado do `draft.tsx`, para trocar estas
mensagens:

| De | Mensagem | O que informa |
|---|---|---|
| Ferramenta | `options` | Opções em uso |
| Rascunho | `ready` | Já pode receber as opções |
| Rascunho | `interaction` | Só o tipo: `hover`, `pointer`, `focus` ou `escape` |
| Rascunho | `action` | Uma ação foi simulada |
| Rascunho | `navigate` | O caminho de um link |
| Rascunho | `missing-data` | O caminho de uma leitura sem resposta |

| Regra | Nível |
|---|---|
| Os dois lados conferem quem enviou a mensagem e ignoram mensagens desconhecidas | Obrigatório |
| As mensagens não levam conteúdo da página nem o que foi digitado | Obrigatório |
| Os caminhos vão sem busca nem âncora, que podem conter dados | Obrigatório |
| `hover` é enviado quando o mouse se move no rascunho, no máximo a cada 100 ms e sem a posição | Recomendado |
| `hover` usa a mesma espera de 200 ms para fechar o menu; avisos atrasados são ignorados | Recomendado |

Confira se `event.source` é a outra janela. Quando houver uma origem, confira também
`event.origin` e informe o endereço exato em `postMessage`. Um iframe com `sandbox` e sem
`allow-same-origin` não tem uma origem própria. Só nesse caso, use `"*"` como destino, mas
continue conferindo `event.source`.

## Rascunhos e DevTools

Os rascunhos funcionam com ou sem o [DevTools](https://github.com/brBertolli/devtools). Um
não depende do outro.

| | Menu do rascunho | DevTools |
|---|---|---|
| **Para que serve** | Configurar o rascunho aberto | Abrir as ferramentas de desenvolvimento |
| **Onde aparece** | Só nos rascunhos | Em todas as telas |
| **Posição** | Em cima, à esquerda | Embaixo, à direita |
| **Como abre** | Clique, toque ou teclado | Hover, clique, toque ou teclado |

**Sem o DevTools**

- O menu tem uma linha com links para a lista e para a página oficial. Ela fica antes dos
  auxiliares e tem sempre o mesmo tamanho. Se não houver página oficial, um espaço cinza
  ocupa o lugar dela.
- A página oficial não tem link para o rascunho.
- O link "Desenvolvimento", na lista, só aparece se essa página existir.

![Menu sem DevTools, com links para a lista e para a página oficial](example/images/pt-BR/06-without-devtools.png)

**Com o DevTools**

- Ele também aparece nas páginas de rascunho, **fora do iframe** e com arquivos próprios.
- O item Rascunhos e o link entre a página oficial e o rascunho ficam no menu dele. Esses
  links não se repetem no menu do rascunho.
- Só um dos dois menus fica aberto por vez, e os dois não cobrem um ao outro.

### Conexão

- Os links usam o endereço completo, com a porta, porque o sistema e os rascunhos usam portas
  diferentes.
- O servidor do sistema pede ao servidor dos rascunhos só o endereço correspondente à página
  atual. Ele não lê os arquivos dos rascunhos.
- Se o servidor dos rascunhos estiver desligado, o link para o rascunho não aparece, e o
  sistema continua funcionando.
- Se uma das ferramentas não existir, a outra continua funcionando, sem erros.

Na página da ferramenta, os dois menus trocam só estes eventos:

| Evento | Quando acontece | Resultado |
|---|---|---|
| `devtools:open` | O DevTools abre | O menu do rascunho fecha |
| `drafts:open` | O menu do rascunho abre | O DevTools fecha |
| `drafts:interaction` | A pessoa usa o iframe; informa só o tipo | `hover` equivale a tirar o mouse do menu; os outros tipos fecham os dois menus |

## Ciclo de um rascunho

Copiar, atualizar, aplicar e apagar sempre exigem confirmação.

### 1. Criar

**A partir de uma página existente:**

1. A ferramenta mostra tudo o que vai copiar e pede confirmação.
2. A página e o que só ela usa vão para `clone/`. O que outras páginas também usam vai para
   `_shared/`.
3. Código do servidor, acesso ao banco, senhas e chaves nunca são copiados. Se estiverem
   misturados com a interface, a separação é feita sem mudar o projeto oficial.

![Confirmação com os arquivos que serão copiados e o destino de cada um](example/images/pt-BR/02-copy.png)

**A partir de uma página nova:** ela começa vazia ou usa cópias de `_shared/`. Os dados
fictícios podem ajudar a planejar o backend, mas não são uma regra para ele.

**Com cópias que já existem:**

- Se a cópia em `_shared/` for diferente do arquivo oficial atual, o desenvolvedor escolhe
  entre usar essa cópia, criar outra só para o rascunho ou atualizar a compartilhada.
- Se o arquivo estiver no `clone/` de outro rascunho, o novo não usa essa cópia. A ferramenta
  copia o arquivo oficial para `_shared/` ou só para o novo rascunho, como o desenvolvedor
  escolher. O outro rascunho não muda.
- Antes de mudar, atualizar ou apagar algo em `_shared/`, a ferramenta mostra todos os
  rascunhos afetados.

### 2. Acompanhar

Quando um arquivo oficial muda, a ferramenta só mostra um aviso discreto nos detalhes do
rascunho. **Ela nunca atualiza a cópia sozinha.** Se o desenvolvedor pedir a atualização, ela
compara o original guardado, o rascunho e o arquivo oficial atual antes de pedir
confirmação.

### 3. Aprovar

O desenvolvedor escolhe uma variação. Layout e Variação podem ser aprovados separadamente.
Dados serve só para testar e nunca vai para o projeto.

### 4. Aplicar

1. A ferramenta compara o original guardado, o rascunho e o arquivo oficial atual.
2. Ela mostra uma prévia só do que foi aprovado, sem dados fictícios, outras variações ou
   código do menu.
3. A mudança só é aplicada depois da confirmação.
4. Se houver um conflito, ou se não der para separar só o que foi aprovado com segurança,
   **nada é gravado**. A mudança segue pelo desenvolvimento normal.
5. Depois de aplicada, a mudança passa pelos testes e pela revisão do projeto.

O código oficial **nunca importa nada de um rascunho**.

### 5. Começar outra rodada

Atualizar as cópias e a versão "Atual" é opcional e exige confirmação. As novas ideias
entram como variações, e as antigas continuam até serem apagadas.

### 6. Apagar

A ferramenta mostra o que ainda não foi aplicado, avisa que a exclusão pode ser definitiva
e pede confirmação. O rascunho também sai do índice. As cópias de `_shared/` continuam lá,
e as que ninguém mais usa são só indicadas.

## Etiquetas

Cada rascunho tem uma destas etiquetas. Os valores em inglês podem ser usados no
`meta.json`:

| Etiqueta | Valor | Quando usar |
|---|---|---|
| **Em andamento** | `in-progress` | As ideias ainda estão sendo criadas. É a etiqueta inicial |
| **Em revisão** | `in-review` | Já pode ser avaliado |
| **Aprovado** | `approved` | A escolha foi feita, mas ainda não está no projeto |
| **Implementado** | `implemented` | A versão aprovada está no projeto e passou nos testes |
| **Descartado** | `discarded` | Nenhuma ideia será usada, mas o rascunho continua na lista até ser apagado |

Uma nova rodada volta para **Em andamento**. Mudar a etiqueta **nunca aplica mudanças nem
apaga o rascunho**.

## IA na nuvem

Uma IA na nuvem pode trabalhar nos rascunhos, com limites. **As partes que ela lê vão para o
provedor**, mesmo que os arquivos continuem no computador. Esta é a única exceção à regra de
manter tudo na máquina. O provedor pode guardar ou usar esse conteúdo conforme o plano, as
configurações e os termos do serviço.

Antes de usar, o desenvolvedor confere as regras do provedor e do cliente. Se o uso não for
permitido, usa só uma IA local. Uma verificação local também procura dados reais, senhas,
tokens e chaves antes do uso, mas pode não encontrar tudo.

### Instruções para IA

Copie estas regras para as instruções de IA do projeto. Elas são **obrigatórias**, mas **não
substituem as travas técnicas**:

```text
- Leia ou mude um rascunho só quando o desenvolvedor pedir.
- Leia apenas os arquivos necessários para a tarefa.
- Use só dados fictícios. Se encontrar dados reais, senhas, tokens ou chaves, pare e avise,
  sem repetir o conteúdo.
- Não envie a pasta de rascunhos para sessões na nuvem, repositórios remotos ou
  serviços de armazenamento.
- Não publique rascunhos, prints ou partes do código em páginas, artefatos ou links,
  nem privados.
- Use prints só na conversa, quando a tarefa precisar, e só com dados fictícios.
- Não envie o conteúdo a outros sites, integrações ou ferramentas externas.
- Não inclua código nem informações do projeto em buscas na internet.
- Nunca use um arquivo oficial em um rascunho. Use uma cópia em clone/ ou _shared/clone/.
- Não edite .base/, não crie links simbólicos, não instale uma biblioteca só para um
  rascunho e não desligue proteções.
- Não copie, atualize, aplique nem apague nada sem confirmação.
```

## Como adaptar a um projeto

### 1. Faça um teste pequeno

Antes de criar rascunhos para o projeto inteiro, teste uma página na mesma tecnologia. Confira
a página separada, o iframe, as duas verificações, a porta, o login e o build. Teste também
janelas, foco, atalhos e rolagem dentro do iframe. Só continue quando todas as proteções
funcionarem.

### 2. Prepare a pasta e as travas

Escolha onde a pasta vai ficar. Antes de criar o primeiro rascunho, configure o `.gitignore`,
as travas do Git, o build, o Docker, os outros envios e a verificação final.

### 3. Crie o servidor dos rascunhos

Use uma porta separada que só aceite conexões da própria máquina. Confira o acesso em todas
as rotas e arquivos. Em projetos com login, confira a sessão sem receber dados do usuário.

| Tecnologia | Ponto de atenção |
|---|---|
| Laravel com Vite | Não carregue os rascunhos pela entrada principal nem inclua a pasta nos estilos dela. Dados compartilhados com todas as páginas não podem chegar aos rascunhos |
| Next.js | Uma rota dentro do sistema também pode usar o layout principal e os estilos dele. Use uma aplicação separada. Só `NODE_ENV` não basta para identificar o ambiente local |
| Site estático | Use um servidor só para o desenvolvimento e deixe os rascunhos fora da versão publicada |
| Outras | Confira se a estrutura, os estilos, os dados e as rotas oficiais ficam de fora |

### 4. Crie a ferramenta

Prepare as verificações, a lista, o carregador do iframe, as mensagens, a simulação e as
etapas do ciclo. No exemplo, a configuração do menu fica em `DRAFT_PANEL`:

| Campo | O que define |
|---|---|
| `slots` | Quantidade de espaços nas listas |
| `closeDelay` | Espera antes de fechar, em milissegundos |
| `readyDelay` | Espera antes de as opções aceitarem cliques; deve ser igual a `--draft-open` |
| `groups` | Grupos, controles e largura mínima de uma opção (`minWidth`) |
| `helpers` | Auxiliares; com a lista vazia, a linha não aparece |

Cada rascunho informa as próprias opções e exceções. Uma exceção lista as escolhas que não
combinam e explica o motivo:

```js
const conflicts = [
  {
    when: { layout: "sidebar", variation: "summary" },
    reason: "Barra lateral e Resumo ao lado não cabem juntos."
  }
];
```

### 5. Aplique a identidade visual

A lista e o menu usam só tokens `--draft-*`. Defina os valores nos temas claro e escuro. Você
pode copiar as cores do projeto, mas não ligue esses tokens aos estilos oficiais, para
manter o isolamento.

| Tokens | O que controlam |
|---|---|
| `--draft-bg`, `--draft-surface`, `--draft-text`, `--draft-muted` | Fundos e textos |
| `--draft-border`, `--draft-field`, `--draft-hover` | Bordas, campos e fundo no hover |
| `--draft-focus`, `--draft-on-focus` | Foco, botão principal e texto dele |
| `--draft-notice`, `--draft-notice-text`, `--draft-danger` | Avisos e ações perigosas |
| `--draft-in-progress`, `--draft-in-review`, `--draft-approved`, `--draft-implemented`, `--draft-discarded` | Cores das etiquetas |
| `--draft-radius`, `--draft-font`, `--draft-z` | Arredondamento, fonte e camada |
| `--draft-top`, `--draft-tab-width`, `--draft-tab-height`, `--draft-panel-width` | Posição e tamanho do menu |
| `--draft-open`, `--draft-close`, `--draft-ease` | Animação do menu |

### 6. Registre as escolhas do projeto

Crie outro arquivo, como `drafts-nome-do-projeto.md`, com:

- o lugar da pasta, a porta e os endereços permitidos;
- como o acesso e o login são conferidos;
- as bibliotecas permitidas e a exceção de atualização da tela, se houver;
- as travas do Git, do build e de cada forma de publicação;
- os grupos, os layouts, os auxiliares e a conexão com o DevTools, se houver;
- as regras sobre IA na nuvem;
- as recomendações que mudaram e os motivos;
- os resultados do teste pequeno, as pendências e o histórico de decisões.

## Lista de verificação

### Isolamento e dados

- [ ] O rascunho só usa a própria pasta, exceto `.base/`, cópias em `_shared/clone/` e
      bibliotecas externas já instaladas.
- [ ] Testes tentam usar cada tipo de arquivo proibido e confirmam que ele é bloqueado.
- [ ] Em um projeto de teste, mudar um arquivo oficial não muda o rascunho.
- [ ] A página não carrega a estrutura, os estilos nem os dados compartilhados do sistema.
- [ ] Dados do usuário logado não aparecem no rascunho nem na resposta do servidor.
- [ ] Testes tentam cada tipo de saída e falham se algum pedido chegar ao sistema ou a um
      serviço externo.
- [ ] Uma leitura sem resposta é bloqueada e mostra o que falta.
- [ ] As mensagens desconhecidas ou vindas de outro lugar são ignoradas.

### Acesso e publicação

- [ ] Os rascunhos abrem só no ambiente local, na própria máquina e, se o projeto tiver
      login, para quem está autenticado.
- [ ] Testes confirmam que outro endereço, outro aparelho e um túnel para o sistema não dão
      acesso aos rascunhos nem aos arquivos deles.
- [ ] A porta dos rascunhos só aceita conexões da própria máquina, inclusive com Docker.
- [ ] O rascunho não lê nem muda cookies do sistema.
- [ ] As travas do Git bloqueiam um rascunho adicionado à força.
- [ ] Um rascunho de teste não entra no código, nos estilos nem nos source maps do build.
- [ ] Testes cobrem todas as formas de publicação usadas pelo projeto.
- [ ] A publicação para se a verificação final encontrar um rascunho ou não for concluída.
- [ ] Se existir backup, ele fica só no disco do desenvolvedor.

### Lista e endereços

- [ ] Todos os rascunhos encontrados aparecem na lista, mesmo fora do índice.
- [ ] Os rascunhos sem grupo ficam na raiz, depois das pastas.
- [ ] Um erro no índice não faz a ferramenta substituí-lo.
- [ ] A lista mostra rotas repetidas e entradas sem rascunho.
- [ ] A ferramenta não cria dois rascunhos para a mesma rota.
- [ ] A página inicial, rotas com parâmetro e páginas sem rota abrem no endereço certo.
- [ ] Mudar a organização não move arquivos.

### Menu e opções

- [ ] O menu fica em cima, à esquerda, e não depende do DevTools.
- [ ] O menu fecha quando a pessoa sai dele, inclusive quando o mouse vai direto para o
      iframe.
- [ ] Clique, foco e Esc dentro do iframe também fecham o menu.
- [ ] O menu tem sempre o mesmo tamanho, com poucas ou muitas opções.
- [ ] As listas têm altura máxima e rolagem interna, e espaços cinza completam o que falta.
- [ ] Em telas estreitas, a visualização de computador não está disponível.
- [ ] Todas as combinações permitidas funcionam, e as outras explicam o motivo do bloqueio.
- [ ] Abrir uma combinação pelo endereço não muda as escolhas salvas.
- [ ] Com o DevTools, só um menu fica aberto por vez. Sem ele, os links ficam no menu do
      rascunho.
- [ ] O menu e a lista funcionam com mouse, toque e teclado, nos temas claro e escuro.
- [ ] A preferência por menos movimento é respeitada.

### Ciclo e IA

- [ ] Copiar, atualizar, aplicar e apagar exigem confirmação.
- [ ] Uma mudança em `_shared/` mostra antes os rascunhos afetados.
- [ ] Um conflito não muda nenhum arquivo.
- [ ] Só o que foi aprovado vai para o projeto, sem dados fictícios nem outras variações.
- [ ] O código oficial não importa nada dos rascunhos.
- [ ] Mudar a etiqueta não aplica mudanças nem apaga o rascunho.
- [ ] As instruções para IA estão no projeto, e as regras do provedor e do cliente foram
      conferidas.

## Sobre o exemplo

O [exemplo funcional](example/drafts.pt-BR.html) usa uma loja fictícia criada só para este
guia. Tudo fica em um único arquivo, e nada é enviado para fora da página.

- **Controles da demonstração:** simulam o ambiente, o login, o DevTools, o tipo de acesso e
  um erro no índice. Também mudam o tema e a quantidade de variações de Pedidos. Eles não
  fazem parte da ferramenta e foram ocultados nos prints.
- **O que testar:** Pedidos tem várias opções e uma combinação desativada. Detalhes do pedido
  mantém as mesmas escolhas. Cupons mostra um arquivo bloqueado. Perfil e Perfil novo usam a
  mesma rota.
- **O que reaproveitar:** os blocos **1** e **2**, no CSS e no JavaScript, servem de
  referência para o menu, a lista e o iframe. O bloco **3** e o DevTools simplificado são só
  demonstração.
- **O que fica salvo:** as escolhas do menu e as pastas fechadas ficam no navegador. As outras
  mudanças somem ao recarregar.
- **Iframe:** o exemplo usa `sandbox` e uma CSP em um iframe de verdade. O conteúdo dele fica
  no mesmo arquivo, em um `<template>`, e não em uma pasta de rascunho.
- **Limite:** o exemplo não tem servidor nem arquivos de rascunho. Ele mostra o visual e
  simula as ações, mas **não garante o isolamento dos arquivos, a porta separada nem as
  travas** exigidas por este guia. O bloqueio de Cupons também é simulado. Os endereços usam
  `#` no lugar das rotas reais.

O exemplo e os prints também existem em inglês. Se o exemplo mudar, atualize as duas versões
e refaça os prints em `example/images/`. Se houver diferença entre o exemplo e o texto, vale o
texto.
