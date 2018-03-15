# Posicionamento do conteúdo

Uma das melhores coisas do CSS é que nos dá a capacidade de posicionar o conteúdo e os elementos numa página de forma quase imaginável, estruturando os nossos projetos e ajudando a tornar o conteúdo mais digerível.

Existem alguns tipos diferentes de posicionamento dentro do CSS, e cada um tem sua própria aplicação. Neste capítulo, vamos ver alguns casos de uso diferentes - criando layouts reutilizáveis e posicionando de forma única elementos únicos - e descreva algumas maneiras de abordar cada um.

###  Posicionamento com flutuadores

Uma maneira de posicionar elementos numa página é com a propriedade flutuante. A propriedade flutuante é bastante versátil e pode ser usada de diversas maneiras.

Essencialmente, a propriedade flutuante permite-nos tirar um elemento, removê-lo do fluxo normal de uma página e posicioná-lo para a esquerda ou para a direita do seu elemento pai. Todos os outros elementos da página fluirão em torno do elemento flutuado. Um elemento `<img>` flutuado ao lado de alguns parágrafos de texto, por exemplo, permitirá que os parágrafos se envolvam em torno da imagem conforme necessário.

Quando a propriedade flutuante é usada em vários elementos ao mesmo tempo, ele oferece a capacidade de criar um layout por elementos flutuantes diretamente ao lado ou oposto um ao outro, como visto em layouts de várias colunas.

A propriedade flutuante aceita alguns valores; os dois valores mais populares são esquerda e direita, que permitem que os elementos sejam flutuados para a esquerda ou para a direita do elemento pai.

`img {`

  `float: left;`

`}`

## Flutuadores na prática

Vamos criar um layout de página comum com um cabeçalho na parte superior, duas colunas no centro e um rodapé na parte inferior. Idealmente, esta página seria marcada usando os elementos `<header>`, `<section>`, `<aside>` e `<footer>` como discutido na Lição 2. Dentro do elemento `<body>`, o HTML pode parecer como isso:

`<header>...</header>`

`<section>...</section>`

`<aside>...</aside>`

`<footer>...</footer>`

## Demonstração de Layout sem flutuadores

### HTML

`<header>`

  `<code>&#60;header&#62;</code>`

`</header>`

`<section>`

  `<code>&#60;section&#62;</code>`

`</section>`

`<aside>`

  `<code>&#60;aside&#62;</code>`

`</aside>`

`<footer>`

  `<code>&#60;footer&#62;</code>`

`</footer>`

### CSS

`code {`

  `background: #2db34a;`

  `border-radius: 6px;`

  `color: #fff;`

  `display: block;`

  `font: 14px/24px "Source Code Pro", Inconsolata, "Lucida Console", Terminal, "Courier New", Courier;`

  `padding: 24px 15px;`

  `text-align: center;`

`}`

`header,`

`section,`

`aside,`

`footer {`

  `margin: 0 1.5% 24px 1.5%;`

`}`

`footer {`

  `margin-bottom: 0;`

`}`

### Resultado

XXXIMAGEM

Aqui, os elementos `<section>` e `<aside>`, como elementos de nível de bloco, serão empilhados um ao outro por padrão. No entanto, queremos que esses elementos fiquem lado a lado. Ao flutuar a `<section>` para a esquerda e a `<aside>` para a direita, podemos posicioná-las como duas colunas uma em frente à outra. O nosso CSS deverá ser assim:

`section {`

  `float: left;`

`}`

`aside {`

  `float: right;`

`}`

Para referência, quando um elemento é flutuado, ele flutuará até a borda de seu elemento pai. Se não houver um elemento pai, o elemento flutuado flutuará até a borda da página.

Quando flutuamos em um elemento, removemos o fluxo normal do documento HTML. Isso faz com que a largura desse elemento seja padrão para a largura do conteúdo dentro dele. Às vezes, como quando criamos colunas para um layout reutilizável, esse comportamento não é desejado. Pode ser corrigido adicionando um valor de propriedade de largura fixa a cada coluna. Além disso, para evitar que os elementos flutuados se toquem, para que o conteúdo de um fique diretamente ao lado do conteúdo do outro, podemos usar a propriedade de margem para criar espaço entre elementos.

Aqui, estamos a ampliar o bloco de código anterior, adicionando uma margem e largura para cada coluna para melhorar o nosso resultado.

`section {`

  `float: left;`

  `margin: 0 1.5%;`

  `width: 63%;`

`}`

`aside {`

  `float: right;`

  `margin: 0 1.5%;`

  `width: 30%;`

`}`

## Demonstração de layout com flutuações

### HTML

`<header>`

  `<code>&#60;header&#62;</code>`

`</header>`

`<section>`

  `<code>&#60;section&#62; <br> float: left;</code>`

`</section>`

`<aside>`

  `<code>&#60;aside&#62; <br> float: right;</code>`

`</aside>`

`<footer>`

  `<code>&#60;footer&#62;</code>`

`</footer>`

### CSS

`code {`

  `background: #2db34a;`

  `border-radius: 6px;`

  `color: #fff;`

  `display: block;`

  `font: 14px/24px "Source Code Pro", Inconsolata, "Lucida Console", Terminal, "Courier New", Courier;`

  `padding: 24px 15px;`

  `text-align: center;`

`}`

`header,`

`section,`

`aside,`

`footer {`

  `margin: 0 1.5% 24px 1.5%;`

`}`

`section {`

  `float: left;`

  `width: 63%;`

`}`

`aside {`

  `float: right;`

  `width: 30%;`

`}`

`footer {`

  `clear: both;`

  `margin-bottom: 0;`

`}`

### Resultado

XXXIMAGEM

## Flutuadores podem alterar o valor de exibição de um elemento

Ao flutuar um elemento, também é importante reconhecer que um elemento é removido do fluxo normal de uma página e isso pode alterar o valor de exibição padrão de um elemento. A propriedade flutuante depende de um elemento com um valor de exibição do bloco e pode alterar o valor de exibição padrão de um elemento se ele ainda não estiver a ser exibido como um elemento de nível de bloco.

Por exemplo, um elemento com um valor de exibição de inline, como o elemento de nível de linha `<span>`, ignora quaisquer valores de propriedade de altura ou largura. No entanto, se esse elemento de nível inline for flutuado, o seu valor de exibição será alterado para bloquear e, em seguida, pode aceitar valores de propriedade de altura ou largura.
À medida que flutuamos elementos, devemos manter um olho em como seus valores de propriedade de exibição são afetados.

Com duas colunas podemos flutuar uma para a esquerda e outra para a direita, mas com mais colunas devemos mudar a nossa abordagem. Digamos, por exemplo, que gostaríamos de ter uma linha de três colunas entre os nossos elementos `<header>` e `<footer>`. Se derrubar o nosso elemento `<aside>` e usar três elementos `<section>`, o nosso HTML pode ser assim:

`<header>...</header>`

`<section>...</section>`

`<section>...</section>`

`<section>...</section>`

`<footer>...</footer>`

Para posicionar estes três elementos `<section>` numa linha de três colunas, em vez de flutuar uma coluna para a esquerda e uma coluna para a direita, vamos flutuar todos os três elementos `<section>` para a esquerda. Também vamos precisar de ajustar a largura dos elementos `<section>` para dar conta das colunas adicionais e levá-las a sentar uma ao lado da outra.

`section {`

  `float: left;`

  `margin: 0 1.5%;`

  `width: 30%;`

`}`

Aqui temos três colunas, todas com valores de largura e margem iguais e tudo flutuou para a esquerda.

## Demonstração de layout com flutuações de 3 colunas

### HTML

`<header>`

  `<code>&#60;header&#62;</code>`

`</header>`

`<section>`

  `<code>&#60;section&#62; <br> float: left;</code>`

`</section>`

`<section>`

  `<code>&#60;section&#62; <br> float: left;</code>`

`</section>`

`<section>`

  `<code>&#60;section&#62; <br> float: left;</code>`

`</section>`

`<footer>`

  `<code>&#60;footer&#62;</code>`

`</footer>`


### CSS

`code {`

  `background: #2db34a;`

  `border-radius: 6px;`

  `color: #fff;`

  `display: block;`

  `font: 14px/24px "Source Code Pro", Inconsolata, "Lucida Console", Terminal, "Courier New", Courier;`

  `padding: 24px 15px;`

  `text-align: center;`

`}`

`header,`

`section,`

`aside,`

`footer {`

  `margin: 0 1.5% 24px 1.5%;`

`}`

`section {`

  `float: left;`

  `width: 30%;`

`}`

`footer {`

  `clear: both;`

  `margin-bottom: 0;`

`}`

### Resultado

XXXIMAGEM

## Limpando e contendo flutuadores

A propriedade float foi originalmente projetada para permitir que o conteúdo envolva imagens. Uma imagem poderia ser flutuada, e todo o conteúdo que envolve essa imagem poderia naturalmente fluir em torno dela. Embora isso seja ótimo para imagens, a propriedade flutuante nunca foi realmente destinada a ser usada para layout e posicionamento, e, portanto, vem com algumas armadilhas.

Uma dessas armadilhas é que, ocasionalmente, os estilos adequados não serão processados ​​num elemento que esteja ao lado ou seja um elemento pai de um elemento flutuado. Quando um elemento é flutuado, ele é retirado do fluxo normal da página e, como resultado, os estilos de elementos em torno desse elemento flutuado podem ser impactados negativamente.

Muitas vezes, os valores de propriedade de margem e preenchimento não são interpretados corretamente, fazendo com que eles se misturem no elemento flutuado; outras propriedades também podem ser afetadas.

Outra armadilha é que o conteúdo às vezes indesejável começa a envolver em torno de um elemento flutuado. A remoção de um elemento do fluxo do documento permite que todos os elementos ao redor do elemento flutuado se envolvam e consumam qualquer espaço disponível em torno do elemento flutuado, o que muitas vezes não é desejado.

Com o nosso exemplo anterior de duas colunas, depois de flutuarmos os elementos `<section>` e `<aside>`, e antes de definir um valor de propriedade de largura em qualquer um deles, o conteúdo dentro do elemento `<footer>` teria envolvido entre os dois flutuados elementos acima, preenchendo qualquer espaço disponível. Consequentemente, o elemento `<footer>` ficaria sentado na calha entre os elementos `<section>` e `<aside>`, consumindo o espaço disponível.

## Demonstração do Layout de flutuadores Limitados ou Contidos

### HTML

`<header>`

  `<code>&#60;header&#62;</code>`

`</header>`

`<section>`

  `<code>&#60;section&#62; <br> float: left;</code>`

`</section>`

`<aside>`

  `<code>&#60;aside&#62; <br> float: right;</code>`

`</aside>`

`<footer>`

  `<code>&#60;footer&#62;</code>`

`</footer>`

### CSS

`code {`

  `background: #2db34a;`

  `border-radius: 6px;`

  `color: #fff;`

  `display: block;`

  `font: 14px/24px "Source Code Pro", Inconsolata, "Lucida Console", Terminal, "Courier New", Courier;`

  `padding: 24px 15px;`

  `text-align: center;`

`}`

`header,`

`section,`

`aside,`

`footer {`

  `margin: 0 1.5% 24px 1.5%;`

`}`

`section {`

  `float: left;`

`}`

`aside {`

  `float: right;`

`}`

`section,`

`aside,`

`footer {`

  `margin-bottom: 0;`

`}`

### Resultado

XXXIMAGEM

Para evitar que o conteúdo se envolva em torno dos elementos flutuados, precisamos de limpar ou conter esses flutuadores e devolver à página ao seu fluxo normal. Vamos prosseguir e observar como limpar flutuadores, e então vamos ver como conter flutuadores.

## Limpar flutuadores

Para limpar flutuadores usamos a propriedade **clear**, que aceita alguns valores diferentes: os valores mais usados são _left_, _right_ e ambos.

`div {`

  `clear: left;`

`}`

O valor _left_ irá limpar os flutuadores esquerdos, enquanto o valor  _right_ limpa os flutuadores direitos. O valor dos dois, no entanto, irá limpar flutuadores esquerdos e direitos e é muitas vezes o valor mais ideal.

Voltando ao nosso exemplo anterior, se usarmos a propriedade **clear** com o valor de ambos no elemento `<footer>`, podemos limpar os carros. É importante que este seja aplicado de forma clara a um elemento que aparece após os elementos flutuados, não antes, para retornar a página ao seu fluxo normal.

`footer {`

  `clear: both;`

`}`

## Demonstração de layout com flutuadores limpos

### HTML

`<header>`

  `<code>&#60;header&#62;</code>`

`</header>`

`<section>`

  `<code>&#60;section&#62; <br> float: left;</code>`

`</section>`

`<aside>`

  `<code>&#60;aside&#62; <br> float: right;</code>`

`</aside>`

`<footer>`

  `<code>&#60;footer&#62; <br> clear: both;</code>`

`</footer>`

### CSS

`code {`

  `background: #2db34a;`

  `border-radius: 6px;`

  `color: #fff;`

  `display: block;`

  `font: 14px/24px "Source Code Pro", Inconsolata, "Lucida Console", Terminal, "Courier New", Courier;`

  `padding: 24px 15px;`

  `text-align: center;`

`}`

`header,`

`section,`

`aside,`

`footer {`

  `margin: 0 1.5% 24px 1.5%;`

`}`

`section {`

  `float: left;`

  `width: 63%;`

`}`

`aside {`

  `float: right;`

  `width: 30%;`

`}`

`footer {`

  `clear: both;`

  `margin-bottom: 0;`

`}`

### Resultado

XXXIMAGEM

## Contendo flutuadores

Em vez de limpar flutuadores, outra opção é conter os flutuadores. Os resultados da contenção de flutuadores comparado com os de limpar são quase iguais; no entanto, conter flutuadores ajuda a garantir que todos os nossos estilos sejam processados adequadamente.

Para conter flutuadores, os elementos flutuados devem residir dentro de um elemento pai. O elemento pai atuará como um recipiente, deixando o fluxo do documento completamente normal fora dele. O CSS para esse elemento pai é mostrado aqui:

`.group:before,`

`.group:after {`

  `content: "";`

  `display: table;`

`}`

`.group:after {`

  `clear: both;`

`}`

`.group {`

  `clear: both;`

  `*zoom: 1;`

`}`

Essencialmente o que o CSS está a fazer é limpar qualquer elemento flutuado dentro do elemento com a classe de grupo e retornar o fluxo do documento de volta ao normal.

Mais especificamente: antes e depois de pseudo-elementos, como mencionado no exercício da Lição 4, são elementos gerados dinamicamente acima e abaixo do elemento com a classe de grupo. Esses elementos não incluem nenhum conteúdo e são exibidos como elementos de nível de tabela, bem como elementos de nível de bloco. O elemento dinamicamente gerado após o elemento com a classe de grupo é limpar os flutuadores dentro do elemento com a classe de grupo, bem como o claro de antes. E, por último, o elemento com a classe de grupo também limpa os flutuadores que podem aparecer acima dele, caso haja um flutuador _left_ ou _right_. Também inclui uma pequena artimanha para obter navegadores mais antigos para correr bem.

É mais código do que o _clear_: ambos; sozinho, mas pode ser bastante útil.

Olhando para o nosso layout de página de duas colunas de antes, poderíamos envolver os elementos `<section>` e `<aside>` com um elemento pai. Esse elemento pai, então, precisa de conter os flutuadores dentro de si. O código seria assim:

### HTML

`<header>...</header>`

`<div class="group">`

  `<section>...</section>`

  `<aside>...</aside>`

`</div>`

`<footer>...</footer>`

### CSS

`.group:before,`

`.group:after {`

  `content: "";`

  `display: table;`

`}`

`.group:after {`

  `clear: both;`

`}`

`.group {`

  `clear: both;`

  `*zoom: 1;`

`}`

`section {`

  `float: left;`

  `margin: 0 1.5%;`

  `width: 63%;`

`}`

`aside {`

  `float: right;`

  `margin: 0 1.5%;`

  `width: 30%;`

`}`

## Demonstração de layout com flutuadores contidos

### HTML

`<header>`

  `<code>&#60;header&#62;</code>`

`</header>`

`<div class="group">`
  
  `<code class="default">&#60;section="group"&#62;</code>`
  
  `<section>`

    `<code>&#60;section&#62; <br> float: left;</code>`

  `</section>`

  `<aside>`

    `<code>&#60;aside&#62; <br> float: right;</code>`

  `</aside>`

`</div>`
  
`<footer>`

  `<code>&#60;footer&#62; <br> clear: both;</code>`

`</footer>`

### CSS

`code {`

  `background: #2db34a;`

  `border-radius: 6px;`

  `color: #fff;`

  `display: block;`

  `font: 14px/24px "Source Code Pro", Inconsolata, "Lucida Console", Terminal, "Courier New", Courier;`

  `padding: 24px 15px;`

  `text-align: center;`

`}`

`.default {`

  `background: none;`

  `color: #666;`

`}`

`.group:before,`

`.group:after {`

  `content: "";`

  `display: table;`

`}`

`.group:after {`

  `clear: both;`

`}`

`.group {`

  `background: #eaeaed;`

  `border-radius: 6px;`

  `clear: both;`

  `*zoom: 1;`

`}`

`.group,`

`header,`

`section,`

`aside,`

`footer {`

  `margin: 0 1.5% 24px 1.5%;`

`}`

`section {`

  `float: left;`

  `width: 63%;`

`}`

`aside {`

  `float: right;`

  `width: 30%;`

`}`

`footer {`

  `margin-bottom: 0;`

`}`

### Resultado

XXXIMAGEM

A técnica mostrada aqui para conter elementos é conhecida como **"clearfix"** e muitas vezes pode ser encontrada em outros sites com o nome da classe de _clearfix ou cf_. Nós escolhemos usar o nome da classe do grupo porque representa um grupo de elementos e expressa melhor o conteúdo.

À medida que os elementos flutuam, é importante ter em atenção a forma como eles afetam o fluxo de uma página e para garantir que o fluxo de uma página seja reiniciado, quer pela eliminação ou a contenção dos flutuadores, conforme necessário. Falhar em manter o controlo de flutuadores pode causar algumas dores de cabeça, especialmente porque as páginas começam a ter várias linhas de múltiplas colunas.

# Na prática

Voltemos ao site da Conferência _Styles_ para tentar flutuar algum conteúdo.

1. Primeiro, antes de começar a flutuar qualquer elemento, vamos fornecer uma maneira de conter esses flutuadores adicionando o **clearfix** ao nosso CSS. Dentro do arquivo main.css, logo abaixo dos nossos estilos de grade, vamos adicionar o **clearfix** no grupo de nomes da classe, assim como antes.

`/*`

  `========================================`

  `Clearfix`

  `========================================`

`*/`

`.group:before,`

`.group:after {`

  `content: "";`

  `display: table;`

`}`

`.group:after {`

  `clear: both;`

`}`

`.group {`

  `clear: both;`

  `*zoom: 1;`

`}`

2. Agora que podemos conter flutuadores, vamos flutuar o elemento principal `<h1>` dentro do elemento `<header>` para a esquerda e permitir que todo o outro conteúdo do cabeçalho ocorra à direita.

Para fazer isso, vamos adicionar uma classe de logotipo ao elemento `<h1>`. Então, dentro do nosso CSS, vamos adicionar uma nova seção de estilos para o cabeçalho principal. Nesta seção, selecionaremos o elemento `<h1>` com a classe de logotipo e, em seguida, flutuamos para a esquerda. 

### HTML

`<h1 class="logo">`

  `<a href="index.html">Styles Conference</a>`

`</h1>`

### CSS

`/*`

  `========================================`

  `Primary header`

  `========================================`

`*/`


`.logo {`

  `float: left;`

`}`

3. Enquanto estivermos aqui, vamos adicionar um pouco mais de detalhes ao nosso logotipo. Começaremos por colocar um elemento `<br>` ou uma quebra de linha entre a palavra **"Styles"** e a palavra **"Conference"** para forçar o texto do nosso logotipo a se sentar em duas linhas.

Dentro do CSS, vamos adicionar uma borda ao topo do nosso logotipo e algum preenchimento vertical para dar ao logotipo um espaço de respiração. 

### HTML

`<h1 class="logo">`

  `<a href="index.html">Styles <br> Conference</a>`

`</h1>`

### CSS

`.logo {`

  `border-top: 4px solid #648880;`

  `padding: 40px 0 22px 0;`

  `float: left;`

`}`

4. Como flutuamos o elemento `<h1>`, queremos conter esse flutuador. O elemento pai mais próximo do elemento `<h1>` é o elemento `<header>`, então queremos adicionar a classe de grupo ao elemento `<header>`. Fazendo isso aplica-se os estilos de esclarecimento que configurámos anteriormente para o elemento `<header>`. 

`<header class="container group">`

  `...`

`</header>`

O elemento `<header>` está a ganhar forma, então vamos ver o elemento `<footer>`. Assim como fizemos com o elemento `<header>`, flutuaremos os nossos direitos autorais para a esquerda dentro do elemento `<small>` e permitir que todos os outros elementos se envolvam em torno dele à direita.

Ao contrário do elemento `<header>`, não vamos usar uma classe diretamente no elemento flutuado. Desta vez, vamos aplicar uma classe ao elemento pai flutuado e usando um seletor CSS exclusivo para selecionar o elemento e, em seguida, flutuá-lo.

Comecemos por adicionar a classe de rodapé primário ao elemento `<footer>`. Como sabemos que vamos flutuar um elemento dentro do elemento `<footer>`, também devemos adicionar a classe de grupo.

`<footer class="primary-footer container group">`

  `...`

`</footer>`

5. Agora que a classe de rodapé primário está no elemento `<footer>`, podemos usar essa classe para pré-qualificar o elemento `<small>` com CSS. Queremos selecionar e flutuar o elemento `<small>` para a esquerda. Não esqueçamos de criar uma nova seção dentro do nosso arquivo main.css para estes estilos de rodapé primários.

`/*`

  `========================================`

  `Primary footer`

  `========================================`

`*/`

`.primary-footer small {`

  `float: left;`

`} `

Para rever, aqui vamos selecionar o elemento `<small>`, que deve residir dentro de um elemento com o valor de atributo de classe de _primary-footer_, como nosso elemento `<footer>`, por exemplo.

7. Por fim, vamos colocar algum preenchimento na parte superior e inferior do elemento `<footer>` para ajudar a separá-lo um pouco mais do resto da página. Nós podemos fazer isso diretamente usando a classe de rodapé primário com um seletor de classe. 

`.primary-footer {`

  `padding-bottom: 44px;`

  `padding-top: 44px;`

`}`

Com todas estas mudanças nos elementos `<header>` e `<footer>`, temos de ter a certeza de que os mudámos em todas as páginas, e não apenas na página index.html.

XXXIMAGEM

# Posicionamento com Inline-Block

Além de usar flutuadores, outra maneira de posicionar o conteúdo é usando a propriedade de exibição em conjunto com o valor do bloco em linha. O método de bloqueio em linha, como discutiremos, é principalmente útil para colocar páginas ou para colocar elementos ao lado uns dos outros dentro de uma linha.

Lembre-se de que o valor do bloco em linha para a propriedade de exibição exibirá elementos dentro de uma linha, permitindo que aceitem todas as propriedades do modelo de caixa, incluindo altura, largura, preenchimento, borda e margem. O uso de elementos de bloqueio em linha permite-nos tirar o máximo proveito do modelo de caixa sem ter que se preocupar com a limpeza de flutuadores.

## Inline-Block na prática

Vejamos no nosso exemplo de três colunas de antes. Começamos por manter o nosso HTML exatamente como está:

`<header>...</header>`

`<section>...</section>`

`<section>...</section>`

`<section>...</section>`

`<footer>...</footer>`

Agora, em vez de flutuarmos os três elementos `<section>`, vamos mudar-lhe os valores de exibição para o bloco in-line, deixando as propriedades de margem e largura de antes sozinhas. O nosso CSS resultante será assim:

`section {`

  `display: inline-block;`

  `margin: 0 1.5%;`

  `width: 30%;`

`}`

Infelizmente, esse código por si só não faz o truque, e o último elemento `<section>` é empurrado para uma nova linha. Lembre-se, porque os elementos do bloco em linha são exibidos na mesma linha um do outro, eles incluem um único espaço entre eles. Quando o tamanho de cada espaço individual é adicionado aos valores de margem de largura e horizontal de todos os elementos da linha, a largura total torna-se muito grande, empurrando o último elemento `<section>` para uma nova linha. Para exibir todos os elementos `<section>` na mesma linha, o espaço em branco entre cada elemento `<section>` deve ser removido.

## Demonstração de elementos de bloqueio em linha com espaço em branco

### HTML

`<header>`

  `<code>&#60;header&#62;</code>`

`</header>`

`<section>`

  `<code>&#60;section&#62; <br> display: <br> inline-block;</code>`

`</section>`
  
`<section>`

  `<code>&#60;section&#62; <br> display: <br> inline-block;</code>`

`</section>`
    
 `<section>`

  `<code>&#60;section&#62; <br> display: <br> inline-block;</code>`

`</section>`

`<footer>`

  `<code>&#60;footer&#62;</code>`

`</footer>`

### CSS

`code {`

  `background: #2db34a;`

  `border-radius: 6px;`

  `color: #fff;`

  `display: block;`

  `font: 14px/24px "Source Code Pro", Inconsolata, "Lucida Console", Terminal, "Courier New", Courier;`

  `padding: 24px 15px;`

  `text-align: center;`

`}`

`header,`

`section,`

`aside,`

`footer {`

  `margin: 0 1.5% 24px 1.5%;`

`}`

`section {`

  `display: inline-block;`

  `width: 30%;`

`}`

`footer {`

  `margin-bottom: 0;`

`}`

### Resultado

XXXIMAGEM

## Removendo espaços entre elementos de bloqueio em linha

Existem várias maneiras de remover o espaço entre os elementos do bloco em linha e alguns são mais complexos do que outros. Vamos nos concentrar em duas das maneiras mais fáceis, ambas acontecendo dentro do HTML.

A primeira solução é colocar cada nova tag de abertura do elemento `<section>` na mesma linha que a tag de fechamento do elemento `<section>` anterior. Em vez de usar uma nova linha para cada elemento, vamos terminar e começar elementos na mesma linha. O nosso HTML poderia ser assim:

`<header>...</header>`

`<section>`

  `...`

`</section><section>`

  `...`

`</section><section>`

  `...`

`</section>`

`<footer>...</footer>`

Escrever elementos do bloco inline desta forma garante que o espaço entre os elementos do bloco em linha dentro do HTML não existe; consequentemente, o espaço não aparecerá quando a página for renderizada.

## Demonstração de elementos de bloqueio em linha sem espaço em branco

### HTML

`<header>`

  `<code>&#60;header&#62;</code>`

`</header>`

`<section>`

  `<code>&#60;section&#62; <br> display: <br> inline-block;</code>`

`</section><section>`

  `<code>&#60;section&#62; <br> display: <br> inline-block;</code>`

`</section><section>`

  `<code>&#60;section&#62; <br> display: <br> inline-block;</code>`

`</section>`

`<footer>`

  `<code>&#60;footer&#62;</code>`

`</footer>`

### CSS

`code {`

  `background: #2db34a;`

  `border-radius: 6px;`

  `color: #fff;`

  `display: block;`

  `font: 14px/24px "Source Code Pro", Inconsolata, "Lucida Console", Terminal, "Courier New", Courier;`

  `padding: 24px 15px;`

  `text-align: center;`

`}`

`header,`

`section,`

`aside,`

`footer {`

  `margin: 0 1.5% 24px 1.5%;`

`}`

`section {`

  `display: inline-block;`

  `width: 30%;`

`}`

`footer {`

  `margin-bottom: 0;`

`}`

### Resultado

XXXIMAGEM

Outra maneira de remover o espaço em branco entre os elementos do bloco em linha é abrir um comentário HTML diretamente após a tag de fechamento de um elemento de bloqueio em linha. De seguida, fechamos o comentário HTML imediatamente antes da próxima tag de abertura do elemento de bloqueio em linha. Fazer isso permite que os elementos do bloco em linha comecem e finalizem em linhas separadas de HTML e "comente" quaisquer espaços potenciais entre os elementos. O código resultante seria assim:

`<header>...</header>`

`<section>`

  `...`

`</section><!--`

`--><section>`

  `...`

`</section><!--`

`--><section>`

  `...`

 `</section>`

 `<footer>...</footer>`

Nenhuma dessas opções é perfeita, mas são úteis. Ou tendem a favorecer o uso de comentários para uma melhor organização, mas a opção escolhida depende inteiramente de você.

# Criando layouts reutilizáveis

Ao construir um site, é sempre melhor escrever estilos modulares que podem ser reutilizados noutros lugares, e os layouts reutilizáveis estão no topo da lista de códigos reutilizáveis. Os Layouts podem ser criados usando flutuadores ou elementos de bloqueio interno, mas qual funciona melhor e porque?

Se é melhor usar flutuadores ou elementos de bloco em linha para estabelecer a estrutura de uma página está aberto ao debate. A minha abordagem é usar elementos de bloqueio interno para criar a grid ou layout de uma página e, em seguida, usar flutuadores quando eu quiser que o conteúdo se envolva em torno de um determinado elemento (como os flutuadores foram destinados a imagens). Geralmente, eu também encontro elementos de bloqueio em linha com mais facilidade de trabalho.

Dito isto, use tudo o que for melhor para si. Se está confortável tanto com uma abordagem como a outra, então utilize a que preferir.

Atualmente, existem novas especificações CSS nos trabalhos - especificamente propriedades baseadas em _flex_ e _grid_ - que ajudarão a abordar a melhor maneira de definir páginas. Fique atento a estes métodos à medida que eles começam a surgir.

# Na prática

Com uma sólida compreensão dos layouts reutilizáveis, chegou o momento de implementar um no nosso site da Conferência Estilos.

1. Para o site da Conferência Estilos, criaremos um layout reutilizável de três colunas usando elementos de bloqueio em linha. Faremos isso de uma maneira que nos permita ter três colunas de largura igual ou duas colunas com a largura total dividida entre elas, dois terços em um e um terço na outra.

Para começar, criamos classes que definam a largura dessas colunas. As duas classes que vamos criar são col-1-3, para um terço e col-2-3, para dois terços. Dentro da secção de grade do nosso arquivo main.css, vamos seguir em frente e definir essas classes e as suas larguras correspondentes.

`.col-1-3 {`

  `width: 33.33%;`

`}`

`.col-2-3 {`

  `width: 66.66%;`

`}`

2. Queremos que ambas as colunas sejam exibidas como elementos do bloco em linha. Precisamos de ter a certeza de que o seu alinhamento vertical está definido para o topo de cada coluna, também.

Vamos criar dois novos seletores que compartilharão os estilos de propriedades de exibição e alinhamento vertical.

`.col-1-3,`

`.col-2-3 {`

  `display: inline-block;`

  `vertical-align: top;`

`} `

Olhando para o CSS novamente, criámos dois seletores de classe, col-1-3 e col-2-3, que são separados com uma vírgula. A vírgula no final do primeiro seletor significa que outro seletor vem a seguir. O segundo seletor é seguido pelo suporte de curvatura de abertura, {, o que significa que as declarações de estilo devem ser a seguir. Por separação de vírgulas entre os seletores, podemos vincular os mesmos estilos a vários seletores ao mesmo tempo.

3. Queremos colocar algum espaço entre cada uma das colunas para ajudar a quebrar o conteúdo. Podemos realizar isso colocando preenchimento horizontal em cada uma das colunas.

Isto funciona bem; no entanto, quando duas colunas estão uma ao lado da outra, a largura do espaço entre elas será o dobro do espaço das colunas externas para a borda da linha. Para equilibrar isso, colocamos todas as nossas colunas dentro de uma grade e adicionamos o mesmo preenchimento das nossas colunas a essa grade.

Vamos usar o nome da classe da grade para identificar a nossa grade e, então, vamos identificar o mesmo preenchimento horizontal para as nossas classes de grade, col-1-3 e col-2-3. Com vírgulas para separar os seletores novamente, o nosso CSS será algo assim: 

`.grid,`

`.col-1-3,`

`.col-2-3 {`

  `padding-left: 15px;`

  `padding-right: 15px;`

`}`

4. Quando estamos a configurar o preenchimento horizontal, precisamos de ter cuidado. Lembre-se, na última lição, criámos um elemento de contêiner, conhecido pela classe de contêiner, para centrar todo o nosso conteúdo numa página dentro de um elemento de 960 píxeis. Atualmente, se nós colocássemos um elemento com a classe de grade dentro de um elemento com a classe de contêiner, os blocos horizontais somariam-se um ao outro, e as nossas colunas não apareceriam proporcionais à largura do resto da página.

Não queremos que isso aconteça, então, teremos que compartilhar alguns dos estilos do conjunto de regras do recipiente com o conjunto de regras da grade. Especificamente, vamos compartilhar a largura de propriedade e valores (para garantir que a nossa página permanece fixada em 960 píxeis de largura) e a margem de propriedade e valores (para centrar qualquer elemento com a classe de grade na página).

Conseguiremos isso, rompendo a regra do recipiente antigo configurada no seguinte: 

`.container,`

`.grid {`

  `margin: 0 auto;`

  `width: 960px;`

`}`

`.container {`

  `padding-left: 30px;`

  `padding-right: 30px;`

`}`

Agora, qualquer elemento com a classe de contêiner ou grade terá 960 píxeis de largura e centrado na página. Além disso, preservámos o preenchimento horizontal existente para qualquer elemento com a classe de contêiner, movendo-o para um conjunto de regras novo e separado.

5. Tudo bem - todo o levantamento pesado necessário para obter os nossos estilos de grade reutilizáveis estão no lugar. Agora é hora de trabalhar no nosso HTML e ver como essas classes funcionam.

Vamos começar com provocações na página inicial, dentro do nosso arquivo index.html, alinhando-os em três colunas. Atualmente, os provocadores estão envolvidos num elemento `<section>` com a classe de recipiente. Queremos mudar essa classe do contêiner para a grade para que possamos começar a colocar colunas dentro dela.

`<section class="grid">`

  `...`

`</section> `

6. Em seguida, queremos adicionar uma classe de col-1-3 a cada um dos elementos `<section>` dentro do elemento `<section>` com a classe de grade. 

`<section class="grid">`

  `<section class="col-1-3">`

    `...`

  `</section>`

  `<section class="col-1-3">`

    `...`

  `</section>`
  
  `<section class="col-1-3">`

    `...`

  `</section>`

`</section>`

7. E por último, porque cada uma de nossas colunas é um elemento de bloqueio em linha, queremos garantir que removemos o espaço em branco vazio entre elas. Usaremos comentários para fazer isso, e vamos adicionar um pouco de documentação, observando cada secção próxima enquanto estivermos nisso para organizar melhor nosso código.

`<section class="grid">`
  
  `<!-- Speakers -->`
  
  `<section class="col-1-3">`

    `...`

  `</section><!--`
  
  `Schedule`
  
  `--><section class="col-1-3">`

    `...`

  `</section><!--`
  
  `Venue`
  
  `--><section class="col-1-3">`

    `...`

  `</section>`

`</section> `

Para rever, na linha 3, deixámos um comentário identificando a secção "Speakers" a seguir. No final da linha 7, abrimos um comentário imediatamente após a tag `</ section>` de fechamento. Dentro desse comentário, na linha 9, identificamos a secção "Agendamento" que virá. Em seguida, fechamos o comentário no início da linha 11, logo antes da marca `<section>` de abertura. Essa mesma estrutura de comentários reaparece nas linhas 13 a 17 entre os dois elementos `<section>`, logo antes da seção "Local". No total, comentamos qualquer espaço em branco potencial entre as colunas, além de usar esses comentários para identificar as nossas secções.

Agora temos uma grade reutilizável de três colunas que suporta vários arranjos, usando colunas de um terço e dois terços de largura. Nossa página inicial agora tem três colunas, quebrando todos os diferentes provocações.

XXXIMAGEM

## Demonstração & Código fonte

Abaixo, podemos visualizar o site da Conferência Styles no seu estado atual, bem como baixar o código-fonte do site no seu estado atual.

XXXLINK

# Elementos de posicionamento exclusivo

De vez em quando, queremos posicionar com precisão um elemento, mas flutuadores ou elementos de bloco inline não farão o truque. Os flutuadores, que removem um elemento do fluxo de uma página, geralmente produzem resultados indesejados à medida que os elementos circundantes circulam em torno do elemento flutuado. Elementos do bloco em linha, a menos que estivéssemos criando colunas, podem ser bastante estranhos para entrar na posição correta. Para essas situações, podemos usar a propriedade de posição em conexão com propriedades de compensação de caixa.

A propriedade de posição identifica como um elemento está posicionado em uma página e se ela aparecerá ou não no fluxo normal de um documento. Isso é usado em conjunto com as propriedades de deslocamento da caixa - superior, direita, inferior e esquerda - que identificam exatamente onde um elemento será posicionado movendo elementos em várias direções diferentes.

Por padrão, cada elemento possui um valor de posição estático, o que significa que ele existe no fluxo normal de um documento e não aceita nenhuma propriedade de compensação de caixa. O valor estático é mais comummente substituído por um valor relativo ou absoluto, o que examinaremos a seguir.

## Posicionamento relativo

O valor relativo para a propriedade da posição permite que os elementos apareçam dentro do fluxo normal de uma página, deixando espaço para um elemento conforme o previsto, enquanto não permite que outros elementos fluam em torno dele; No entanto, ele também permite que a posição de exibição de um elemento seja modificada com as propriedades de compensação de caixa. Por exemplo, considere o seguinte HTML e CSS:

### HTML

`<div>...</div>`

`<div class="offset">...</div>`

`<div>...</div>`

### CSS

`div {`

  `height: 100px;`

  `width: 100px;`

`}`

`.offset {`

  `left: 20px;`

  `position: relative;`

  `top: 20px;`

`}`

## Demonstração de posicionamento relativo

XXXIMAGEM

Aqui, o segundo elemento `<div>`, o elemento com a classe de deslocamento, possui um valor de posição de propriedades relativas e de compensação de caixa, esquerda e superior. Isso preserva a posição original do elemento e outros elementos não podem mover-se para este espaço. Além disso, as propriedades de deslocamento da caixa reposicionam o elemento, empurrando-o 20 píxeis da esquerda e 20 píxeis da parte superior da sua localização original.

Com elementos relativamente posicionados, é importante saber que as propriedades de compensação de caixa identificam onde um elemento será movido de determinada posição original. Assim, a propriedade esquerda com um valor de 20 píxeis realmente empurrará o elemento para a direita, da esquerda, 20 píxeis. A propriedade superior com um valor de 20 píxeis, então, empurrará um elemento para a parte inferior, da parte superior, 20 píxeis.

Quando posicionamos o elemento usando as propriedades de compensação de caixa, o elemento sobrepõe o elemento abaixo dele em vez de mover esse elemento como as propriedades de margem ou preenchimento.

## Posicionamento Absoluto

O valor absoluto para a propriedade de posição é diferente do valor relativo em que um elemento com um valor de posição absoluto não aparecerá dentro do fluxo normal de um documento e o espaço e posição original do elemento absolutamente posicionado não serão preservados.

Além disso, os elementos absolutamente posicionados são movidos em relação ao seu elemento pai mais próximo. Se um elemento pai relativamente posicionado não existir, o elemento absolutamente posicionado será posicionado em relação ao elemento` <body>`. Isso é um pouco de informação; Vamos dar uma olhada em como isso funciona dentro de algum código:

### HTML

`<section>`

  `<div class="offset">...</div>`

`</section>`

### CSS

`section {`

  `position: relative;`

`}`

`div {`

  `position: absolute;`

  `right: 20px;`

  `top: 20px;`

`}`

## Demonstração de posicionamento absoluto

### HTML

`<section>`
  
  `<code>&#60;section&#62; <br> position: relative;</code>`

  `<div class="offset">`

    `<code>&#60;div class="offset"&#62; <br> position: absolute;  <br> right: 20px; <br> top: 20px;</code>`

  `</div>`

`</section>`

### CSS

`code {`

  `color: #666;`

  `font: 14px/24px "Source Code Pro", Inconsolata, "Lucida Console", Terminal, "Courier New", Courier;`

`}`

`section,`

`.offset,`

`.offset code {`

  `border-radius: 6px;`

  `padding: 24px 30px;`

`}`

`section {`

  `background: #eaeaed;`

  `height: 145px;`

  `position: relative;`

`}`

`.offset,`

`.offset code {`

  `height: 96px;`

  `position: absolute;`

  `width: 160px;`

`}`

`.offset {`

  `border: 2px dashed #9799a7;`

  `right: 0;`

  `top: 0;`

`}`

`.offset code {`

  `background: #2db34a;`

  `color: #fff;`

  `display: block;`

  `right: 20px;`

  `top: 20px;`

`}`

### Resultado

XXXIMAGEM

Neste exemplo, o elemento `<section>` está relativamente posicionado, mas não inclui nenhuma propriedade de compensação de caixa. Consequentemente, sua posição não muda. O elemento `<div>` com uma classe de deslocamento inclui um valor de posição absoluto. Como o elemento <section> é o elemento pai relativamente posicionado mais próximo ao elemento `<div>`, o elemento `<div>` será posicionado em relação ao elemento `<section>`.

Com elementos relativamente posicionados, as propriedades de compensação de caixa identificam em qual direção um elemento seria movido em relação a si próprio. Com elementos absolutamente posicionados, as propriedades de compensação de caixa identificam em qual direção um elemento será movido em relação ao seu elemento pai mais próximo.

Como resultado das propriedades de deslocamento da caixa direita e superior, o elemento `<div>` aparecerá 20 píxeis da direita e 20 píxeis da parte superior da `<section>`.

Como o elemento `<div>` está absolutamente posicionado, ele não se enquadra no fluxo normal da página e se sobrepõe a todos os elementos circundantes. Além disso, a posição original do `<div>` não é preservada, e outros elementos podem ocupar esse espaço.

Normalmente, a maioria do posicionamento pode ser manuseado sem o uso da propriedade da posição e das propriedades do deslocamento da caixa, mas em certos casos eles podem ser extremamente úteis.

# Resumo

Aprender a posicionar conteúdo dentro de HTML e CSS é um grande passo para dominar os dois idiomas. Adicione a isso o modelo da caixa, e estamos bem no nosso caminho para nos tornarmos desenvolvedores front-end.

Para rever, nesta lição falámos do seguinte:

* O que são os flutuadores e como usá-los para posicionar o conteúdo

* Como limpar e conter elementos flutuados

* Como posicionar o conteúdo com elementos do bloco em linha

* Como remover o espaço em branco entre os elementos do bloco em linha

* Como posicionar o conteúdo de forma única com elementos relativamente e absolutamente posicionados

Estamos a adicionar novas habilidades em cada lição, vamos continuar. De seguida, a tipografia!








