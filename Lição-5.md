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










