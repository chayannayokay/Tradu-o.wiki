### Lição 1

# Construindo a tua primeira página web
Se conseguir, imagine como era antes da invenção da Internet. Os sites não existiam, e os livros, impressos em papel e firmemente vinculados, foram a sua principal fonte de informação. Foi preciso um esforço considerável - e leitura - para encontrar a informação exata que se estava à procura.

Hoje podemos abrir um navegador da Web, ir para o seu motor de busca de escolha e procurar. Qualquer informação que se possa imaginar recai na ponta dos dedos. E é provável que alguém em algum lugar tenha construído um site com a sua busca exata em mente.

Dentro deste livro, vou mostrar-lhe como construir os seus próprios sites usando as duas linguagens de computador mais dominantes - HTML e CSS.

Antes de começar a aprender a construir sites com HTML e CSS, é importante compreender as diferenças entre os dois idiomas, a sintaxe de cada idioma e algumas terminologias comuns.


# O que é HTML & CSS?

HTML, HyperText Markup Language, fornece estrutura de conteúdo e significado, definindo esse conteúdo como, por exemplo, títulos, parágrafos ou imagens. CSS ou Cascading Style Sheets, é um idioma de apresentação criado para modelar a aparência do conteúdo, usando, por exemplo, tipos de letra ou cores.

Os dois idiomas - HTML e CSS - são independentes um do outro e devem permanecer assim. O CSS não deve ser escrito dentro de um documento HTML e vice-versa. Como regra, o HTML representa sempre o conteúdo e o CSS representa sempre a aparência desse conteúdo.

Com esta compreensão da diferença entre HTML e CSS, vamos mergulhar em HTML com mais detalhes.

# Compreendendo os termos comuns de HTML 

Ao começar o HTML, provavelmente encontrará novos termos, e muitas vezes estranhos. Ao longo do tempo, vai-se tornando mais familiar com todos eles, mas os três termos HTML comuns pelos quais deve começar são elementos, tags e atributos.

### Elementos

Elementos são designadores que definem a estrutura e o conteúdo dos objetos dentro de uma página. Alguns dos elementos mais utilizados incluem múltiplos níveis de títulos (identificados como `<h1>` através de elementos `<h6>`) e parágrafos (identificados como o elemento `<p>`); A lista continua a incluir os elementos `<a>`, `<div>`, `<span>`, `<strong>` e `<em>`, e muito mais.

Os elementos são identificados pelo uso de suportes de ângulos inferiores e maiores, <>, em torno do nome do elemento. 

Assim, um elemento se parecerá com o seguinte:

1. `<a>`

### Tags

O uso de contornos inferiores e maiores do que em torno de um elemento cria o que é conhecido como uma etiqueta. As tags geralmente ocorrem em pares de tags de abertura e fechamento.

Uma marca de abertura marca o início de um elemento. Consiste num sinal menor < seguido pelo nome de um elemento, e terminando com um sinal maior >, por exemplo, `<div>`.

Uma marca de fechamento marca o fim de um elemento. Consiste num sinal menor < seguido por uma barra inclinada / e o nome do elemento, terminando com um sinal maior >, por exemplo, `</ div>`.

O conteúdo que cai entre as tags de abertura e de fechamento é o conteúdo desse elemento. Um link âncora, por exemplo, terá uma tag de abertura de `<a>` e uma tag de fechamento de `</a>`. O que cai entre essas duas tags será o conteúdo do link de âncora.

Então, as tags de âncora ficam algo parecido a isto:

1. `<a>`...`</a>`

###  Atributos

Os atributos são propriedades usadas para fornecer informações adicionais sobre um elemento. Os atributos mais comuns incluem o atributo id, que identifica um elemento, o atributo de classe, que classifica um elemento, o atributo src, que especifica uma fonte para conteúdo incorporável, e o atributo href, que fornece uma referência de hiperlink para um recurso vinculado.

Os atributos são definidos dentro da etiqueta de abertura, após o nome de um elemento. Geralmente, os atributos incluem um nome e um valor. O formato desses atributos consiste no nome do atributo seguido por um sinal de igual e, em seguida, por um valor de atributo cotado. Por exemplo, um elemento `<a>` que inclua um atributo href pareceria o seguinte:

1. `<a href="http://shayhowe.com/">Shay Howe</a>`

XXXIMAGEM

O código anterior exibirá o texto "Shay Howe" na página Web e vai conduzir os usuários a http://shayhowe.com/, depois de clicar no texto "Shay Howe". O elemento âncora é declarado com as tags de abertura `<a>` e fechando `</a>` abrangendo o texto, e o atributo e valor de referência de hiperlinks são declarados com href = "http://shayhowe.com" na tag de abertura.

XXXIMAGEM

Agora que tem conhecimento de quais são os elementos, tags e atributos HTML, vamos dar uma olhada na nossa primeira página web. Se alguma coisa parece nova aqui, sem preocupações - vamos decifrá-lo à medida que avançamos.

# Configurando a Estrutura do Documento HTML

Os documentos HTML são documentos de texto simples guardados com uma extensão de arquivo .html em vez de uma extensão de arquivo .txt. Para começar a escrever HTML, precisa primeiro de um editor de texto simples que esteja com vontade de usar. Infelizmente, isso não inclui o Microsoft Word ou Páginas, pois esses são editores de texto rico. Dois dos editores de texto simples mais populares para escrever HTML e CSS são Dreamweaver e Sublime Text. Alternativas gratuitas também incluem Notepad ++ para Windows e TextWrangler para Mac.

Todos os documentos HTML possuem uma estrutura necessária que inclui a seguinte declaração e elementos: `<! DOCTYPE html>`, `<html>`, `<head>` e `<body>`.

A declaração do tipo de documento, ou `<! DOCTYPE html>`, informa os navegadores da web que a versão do HTML está sendo usada e é colocada no início do documento HTML. Como usaremos a versão mais recente do HTML, a nossa declaração de tipo de documento é simplesmente `<! DOCTYPE html>`. Após a declaração do tipo de documento, o elemento `<html>` significa o início do documento.

Dentro do elemento `<html>`, o elemento `<head>` identifica a parte superior do documento, incluindo quaisquer metadados (informações que acompanham a página). O conteúdo dentro do elemento `<head>` não é exibido na própria página da web. Em vez disso, pode incluir o título do documento (que é exibido na barra de título na janela do navegador), links para qualquer arquivo externo ou qualquer outro metadado benéfico.

Todo o conteúdo visível dentro da página Web entrará no elemento `<body>`. Uma quebra de uma estrutura de documento HTML típica será parecida a isto:

 `<!DOCTYPE html>`

`<html lang="en">`
  
`<head>`
   
 `<meta charset="utf-8">`
   
 `<title>Hello World</title>`
 
 `</head>`
 
 `<body>`
   
 `<h1>Hello World</h1>`
   
 `<p>This is a web page.</p>`
 
 `</body>`

`</html>`


XXXIMAGEM

O código anterior mostra o documento que começa com a declaração do tipo de documento, `<! DOCTYPE html>`, seguido diretamente pelo elemento `<html>`. Dentro do elemento `<html>` vêm os elementos `<head>` e `<body>`. O elemento `<head>` inclui a codificação de caracteres da página através da tag `<meta charset = "utf-8">` e o título do documento através do elemento `<title>`. O elemento `<body>` inclui um título através do elemento `<h1>` e um parágrafo através do elemento `<p>`. Como o título e o parágrafo estão juntos no elemento `<body>`, eles estão visíveis na página da Web.

Quando um elemento é colocado dentro de outro elemento, também conhecido como nested, é uma boa ideia ignorar esse elemento para manter a estrutura do documento bem organizada e legível. No código anterior, ambos os elementos `<head>` e `<body>` foram juntos e recuados - dentro do elemento `<html>`. O padrão de recuo para elementos continua à medida que novos elementos são adicionados dentro dos elementos `<head>` e `<body>`.

### Elementos de fecho automático

No exemplo anterior, o elemento `<meta>` tinha apenas uma tag e não incluiu uma tag de fecho. Não tenha medo, foi intencional. Nem todos os elementos consistem em abrir e fechar tags. Alguns elementos simplesmente recebem o seu conteúdo ou comportamento de atributos dentro de uma única tag. O elemento `<meta>` é um desses elementos. O conteúdo do elemento `<meta>` anterior é atribuído com o uso do atributo e valor do charset. Outros elementos comuns autoclosing (fecho automático) incluem:


* `<br>`

* `<img>`

* `<meta>`

* `<wbr>`

* `<embed>`

* `<input>`

* `<param>`

* `<hr>`

* `<link>`

* `<source>`

A estrutura descrita aqui, fazendo uso dos tipos de documento `<! DOCTYPE html>` e `<html>`, `<head>` e `<body>`, é bastante comum. Nós queremos manter essa estrutura de documentos à mão, pois vai ser utilizada frequentemente enquanto criamos novos documentos HTML.

### Validação de código

Por mais cuidado que se tenha quando escrevemos o nosso código, inevitavelmente cometemos erros. Felizmente, ao escrever HTML e CSS, temos validadores para verificar o nosso trabalho. O W3C construiu validadores HTML e CSS que irão verificar o código de erros. A validação do nosso código não só ajuda a renderizar corretamente em todos os navegadores, mas também nos ensina as melhores práticas para escrever código.

# Na prática

Como web designers e desenvolvedores de front-end, temos o luxo de participar numa série de ótimas conferências dedicadas ao nosso ofício. Vamos fazer a nossa própria conferência, Conferência Styles, e criar um site para isso ao longo das seguintes lições. Aqui vamos nós!

1. Vamos abrir o nosso editor de texto, crie um novo arquivo chamado index.html e guarde-o num local onde não se esqueça. Eu vou criar uma pasta no Ambiente de trabalho chamada "conferência de estilos" e guardar esse arquivo lá; Sinta-se livre para fazer o mesmo.

2. Dentro do arquivo index.html, vamos adicionar a estrutura do documento, incluindo o tipo de documento `<! DOCTYPE html>` e os elementos `<html>`, `<head>` e `<body>`. 



`<!DOCTYPE html>`

`<html lang="en">`

  `<head>`

  `</head>`

  `<body>`

  `</body>`

`</html>`

3. Dentro do elemento `<head>`, vamos adicionar os elementos `<meta>` e `<title>`. O elemento `<meta>` deve incluir o atributo e o valor do charset apropriado, enquanto o elemento `<title>` deve conter o título da página - digamos "Styles Conference".

`<head>`

  `<meta charset="utf-8">`

  `<title>Styles Conference</title>`

`</head>` 

4. Dentro do elemento `<body>`, vamos adicionar elementos `<h1>` e `<p>`. O elemento `<h1>` deve incluir o título que desejamos incluir: vamos usar "Conferência Styles" novamente - e o elemento `<p>` deve incluir um parágrafo simples para apresentar a nossa conferência.

`<body>`

  `<h1>Styles Conference</h1>`

  `<p>Every year the brightest web designers and front-end developers descend on Chicago to discuss the latest technologies. Join us this August!</p>`

`</body>`

5. Agora é hora de ver como ficou! Vamos encontrar o nosso arquivo index.html (dentro da pasta "conferência de estilos" no Ambiente de trabalho). Ao clicar duas vezes neste arquivo ou arrastá-lo para um navegador da Web, ele vai abrir para que o possamos analisar. 

XXXIMAGEM

Vamos mudar um pouco as engrenagens, afastando-nos do HTML, dê uma olhada no CSS. Lembre-se, HTML definirá o conteúdo e a estrutura de nossas páginas web, enquanto o CSS definirá o estilo visual e a aparência de nossas páginas web.

# Compreendendo os termos comuns do CSS 

Além dos termos HTML, existem alguns termos comuns do CSS que talvez queira familiarizar-se. Esses termos incluem seletores, propriedades e valores. Tal como acontece com a terminologia em HTML, quanto mais se trabalha com CSS, mais esses termos se tornarão uma segunda natureza.

### Seletores

À medida que os elementos são adicionados a uma página Web, eles podem ser denominados usando o CSS. Um seletor designa exatamente qual elemento ou elementos dentro do nosso HTML para segmentar e aplicar estilos (como cor, tamanho e posição). Os seletores podem incluir uma combinação de qualificadores diferentes para selecionar elementos exclusivos, tudo dependendo da especificidade que desejamos ter. Por exemplo, podemos querer selecionar cada parágrafo numa página, ou talvez desejamos selecionar apenas um parágrafo específico numa página.

Os seletores geralmente segmentam um valor de atributo, como um valor id ou classe, ou segmentam o tipo de elemento, como `<h1>` ou `<p>`.

Dentro do CSS, os seletores são seguidos com suportes curly, {}, que abrangem os estilos a serem aplicados ao elemento selecionado. O seletor aqui está segmentando todos os elementos `<p>`.

p { ... }

### Propriedades

Uma vez que um elemento é selecionado, uma propriedade determina os estilos que serão aplicados a esse elemento. Os nomes das propriedades caem após um seletor, dentro dos suportes curly, {}, e imediatamente antes a dois pontos,:. Existem inúmeras propriedades que podemos usar, como fundo, cor, tamanho da letra, altura e largura, e as novas propriedades são frequentemente adicionadas. No código a seguir, vamos definir as propriedades de cor e tamanho da letra a serem aplicadas a todos os elementos `<p>`.

p {

  color: ...;

  font-size: ...;

}

### Valores

Até agora, selecionámos um elemento com um seletor e determinámos o estilo que gostaríamos de aplicar com uma propriedade. Agora, podemos determinar o comportamento dessa propriedade com um valor. Os valores podem ser identificados como o texto entre os dois pontos, e o ponto-e-vírgula; Aqui vamos selecionar todos os elementos `<p>` e definir o valor da propriedade de cor como laranja e o valor da propriedade tamanho da letra para ser 16 pixels.

p {

  color: orange;

  font-size: 16px;

}

Para rever, no CSS, o nosso conjunto de regras começa com o seletor, que é seguido imediatamente por suportes curly. Estes suportes curly são declarações que consistem em pares de propriedades e valores. Cada declaração começa com uma propriedade, que é seguida por dois pontos, o valor da propriedade e, finalmente, um ponto e vírgula.

É uma prática comum induzir os pares de propriedades e valores dentro dos suportes curly. Tal como acontece com o HTML, estas indentações ajudam a manter o nosso código organizado e legível.

XXXIMAGEM

Conhecer alguns termos comuns e a sintaxe geral do CSS é um excelente começo, mas temos mais alguns itens para aprender antes de avançar para o mais profundo. Especificamente, precisamos de examinar mais de perto como funcionam os seletores dentro do CSS.

# Trabalhando com os Seletores

Os seletores, como mencionado anteriormente, indicam quais os elementos HTML que estão a ser desenhados. É importante entender completamente como usar os seletores e como eles podem ser alavancados. O primeiro passo é familiarizar-se com os diferentes tipos de seletores. Começaremos com os seletores mais comuns: tipo, classe e seletores de ID.

## Selectores de tipo

###  CSS

div { ... }

###  HTML

`<div>...</div> `
         
`<div>...</div>`

## Seletores de classe

Os seletores de classe permitem-nos selecionar um elemento com base no valor do atributo da classe do elemento. Os seletores de classe são um pouco mais específicos do que os seletores de tipo, pois selecionam um grupo específico de elementos ao invés de todos os elementos de um tipo.

Os seletores de classe permitem-nos aplicar os mesmos estilos a diferentes elementos ao mesmo tempo usando o mesmo valor de atributo de classe em vários elementos.

Dentro do CSS, as classes são indicadas por um período de liderança,., Seguido pelo valor do atributo da classe. Aqui, o seletor de classe selecionará qualquer elemento que contenha o valor do atributo da classe de _awesome_, incluindo elementos de divisão e parágrafo.

###  CSS

.awesome { ... }

###  HTML

`<div class="awesome">...</div>`

`<p class="awesome">...</p>`

## Selectores de ID

Os seletores de identidade são ainda mais precisos do que os seletores de classe, pois visam apenas um elemento exclusivo por vez. Assim como os seletores de classe usam o valor do atributo de classe de um elemento como seletor, os seletores ID usam o valor do atributo id de um elemento como seletor.

Independentemente do tipo de elemento que aparece, os valores de atributo id só podem ser usados uma vez por página. Se forem utilizados, eles devem ser reservados para elementos significativos.

Dentro do CSS, os seletores ID são indicados por um sinal de hash principal, #, seguido do valor do atributo id. Aqui, o seletor ID só selecionará o elemento que contém o valor do atributo id de _shayhowe_.

###  CSS

#shayhowe { ... }

###  HTML

`<div id="shayhowe">...</div>`





    
    
    
    
    
    
    



