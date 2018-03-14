### Lição 2
#  Conhecer HTML

Com a nossa introdução ao HTML e ao CSS completa, está na hora de ir um pouco mais fundo em relação a HTML e analisar os vários componentes que fazem parte desta linguagem.

Para começar a construir websites, precisamos de aprender um pouco sobre quais são os elementos HTML  que são melhores para exibir os diferentes tipos de conteúdo. Também é importante entender como é que os elementos são visualmente exibidos numa página web, bem como o que os diferentes elementos significam semanticamente.

# Visão geral semântica

Então, o que é exatamente semânticas? A semântica em HTML é a prática de dar conteúdo no significado e estrutura da página usando o elemento apropriado. O código semântico descreve o valor do conteúdo numa página, independentemente do estilo ou aparência desse conteúdo. Existem vários benefícios para o uso de elementos semânticos, incluindo a possibilidade de computadores, leitores de ecrã, mecanismos de busca e outros dispositivos para ler e entender o conteúdo de uma página Web. Além disso, o HTML semântico é mais fácil de trabalhar, pois mostra claramente sobre o que é cada conteúdo.

Avançando, à medida que novos elementos são introduzidos, falaremos sobre o que realmente significam esses elementos e o tipo de conteúdo que melhor representam. Antes de fazer isso, no entanto, vejamos dois elementos - `<div>`s e `<span>`s - que na verdade não possuem nenhum valor semântico. Eles existem apenas para fins de estilo.

# Identificar divisões e espaços

Divisões, ou` <div>`s, e `<span>`s são elementos HTML que atuam como conteúdo exclusivamente para fins de estilo. Como conteúdos genéricos, eles não possuem nenhum significado abrangente ou valor semântico. Os parágrafos são semânticos em que o conteúdo dentro de um elemento `<p>`é conhecido e entendido como um parágrafo. `<div>`s e `<span>`s não possuem tal significado e são simplesmente conteúdo.


### Bloco vs elementos em linha

A maioria dos elementos são elementos de nível em bloco ou em linha. Qual é a diferença?

Os elementos de nível do bloco começam numa nova linha, empilhando um em cima do outro e ocupando qualquer largura disponível. Os elementos de nível do bloco podem ser juntos um ao outro e podem envolver elementos de nível interno. Veremos, com maior frequência, elementos de nível do bloco usados para partes maiores de conteúdo, como parágrafos.

Os elementos de nível interno não começam numa nova linha. Eles caem no fluxo normal de um documento, alinhando-se um após o outro e apenas mantêm a largura do seu conteúdo. Os elementos de nível interno podem ser juntos um ao outro, no entanto, eles não podem conter elementos de nível do bloco. Nós geralmente vemos elementos de nível interno com partes menores de conteúdo, como algumas palavras.



Ambos `<div>`s e `<span>`s, são extremamente valiosos ao construir um site na medida em que eles nos dão a capacidade de aplicar estilos direcionados a um conjunto de conteúdo contido.

Um `<div>` é um elemento de nível de bloco que é comumente usado para identificar grandes agrupamentos de conteúdo e que ajuda a criar o layout e o design de uma página web. A `<span>`, por outro lado, é um elemento de nível interno comumente usado para identificar agrupamentos menores de texto dentro de um elemento de nível de bloco.

Normalmente, vemos `<div>`s e `<span>`s com atributos de classe ou id para fins de estilo. Escolher um valor de atributo de classe ou id, ou nome, requer um pouco de cuidado. Queremos escolher um valor que se refira ao conteúdo de um elemento, não necessariamente a aparência de um elemento.

Por exemplo, se tivermos um `<div>` com um fundo laranja que contenha links de social media, o nosso primeiro pensamento pode ser dar ao `<div>` um valor de classe laranja. O que acontece se esse fundo laranja for mais tarde mudado para azul? Ter um valor de classe laranja já não faz sentido. Uma escolha mais sensata para um valor de classe seria social, pois pertence ao conteúdo do `<div>`, e não ao estilo.



XXXIMAGEM


### Comentários em HTML & CSS

O código anterior inclui pontos de exclamação dentro do HTML, e está tudo bem. Esses não são elementos, são comentários.

HTML e CSS dão nos a possibilidade de deixar comentários dentro do nosso código, e qualquer conteúdo dentro de um comentário não será exibido na página web. Os comentários ajudam a manter os nossos arquivos organizados, permitem definir lembretes e fornecer uma maneira de nós gerirmos de forma mais eficiente o nosso código. Os comentários tornam se  especialmente úteis quando há várias pessoas a trabalhar nos mesmos arquivos.

Os comentários em HTML começam com `<! - e terminam com ->`. Os comentários do CSS começam com `/ * e terminam com * /`.


# Usar elementos baseados em texto

Muitas formas diferentes de media e conteúdo existem online; no entanto, o texto é predominante. Consequentemente, há uma série de elementos diferentes para exibir texto numa página web. Por enquanto, vamos nos concentrar nos elementos mais populares, incluindo títulos, parágrafos, texto em negrito para mostrar importância e itálico para a ênfase. Mais tarde, dentro da Lição 6, "Trabalhando com Tipografia", analisaremos mais de perto o estilo de texto.


### Títulos

Os títulos são elementos de nível do bloco, e eles vêm em seis rankings diferentes,`<h1>` a `<h6>`. Os títulos ajudam a dividir rapidamente o conteúdo e estabelecer hierarquia e são identificadores de chave para utilizadores que lêem uma página. Eles também ajudam os motores de busca a indexar e determinar o conteúdo em uma página.

Os títulos devem ser usados numa ordem que seja relevante para o conteúdo de uma página. O título principal de uma página ou secção deve ser marcado com um elemento `<h1>`, e os títulos subsequentes devem usar os elementos `<h2>`, `<h3>`,` <h4>`, `<h5>` e `<h6>` conforme necessário.

Cada nível de título deve ser usado onde é semanticamente avaliado, e não deve ser usado para tornar o texto em negrito ou grande - existem outras formas melhores de fazer isso.

Aqui está um exemplo de HTML para todos os diferentes níveis de cabeçalho e a exibição resultante em uma página Web.


XXXIMAGEM

### Título Demo

XXXIMAGEM


### Paragrafos

Os títulos são frequentemente seguidos de parágrafos de suporte. Os parágrafos são definidos usando o elemento de nível do bloco `<p>`. Os parágrafos podem aparecer um após o outro, adicionando informações a uma página conforme desejado. Aqui está um exemplo de como configurar parágrafos.


XXXIMAGEM

### Paragrafo Demo

XXXIMAGEM

### Texto em negrito com forte

Para por o texto em negrito e colocar uma forte importância nisso, usaremos o elemento `<strong>` em nível de linha. Existem dois elementos que serão em negrito para nós: os elementos `<strong>` e `<b>`. É importante compreender a diferença semântica entre os dois.

O elemento `<strong>` é utilizado semanticamente para dar uma grande importância ao texto e, portanto, é a opção mais popular para o texto em negrito. O elemento `<b>`, por outro lado, semanticamente significa deslocalizar estilisticamente o texto, o que nem sempre é a melhor escolha para o texto que merece atenção proeminente. Temos que avaliar o significado do texto que desejamos definir como negrito e escolher um elemento em conformidade.

Aqui estão as duas opções de HTML para criar texto em negrito em ação:


XXXIMAGEM

### Texto em negrito com forte demonstração

XXXIMAGEM

### Texto com ênfase em Itálico

Para colocar o texto em itálico, colocando ênfase nisso, usamos o elemento em nível de linha `<em>`. Tal como acontece com os elementos para texto em negrito, existem dois elementos diferentes que iram por o texto em itálico, cada um com um significado semântico ligeiramente diferente.

O elemento `<em>` é usado semanticamente para colocar uma ênfase stressada no texto; é, portanto, a opção mais popular para o texto em itálico. A outra opção, o elemento `<i>`, é usada semanticamente para transmitir texto em uma voz ou tom alternativo, quase como se fosse colocado entre aspas. Mais uma vez, precisamos avaliar o significado do texto que queremos em itálico e escolher um elemento em conformidade.

Aqui está o código HTML para itálico:

XXXIMAGEM

### Texto Itálico com Emphasis Demo

XXXIMAGEM

Esses elementos de nível de texto são bastante úteis para dar vida ao nosso conteúdo. Além disso, existem elementos estruturalmente baseados. Enquanto os elementos baseados em texto identificam títulos e parágrafos, elementos estruturais identificam grupos de conteúdo, como cabeçalhos, artigos, rodapés e por adiante. 


# Estrutura de construção

Durante a maior parte do tempo, a estrutura de uma página web foi construída usando divisões. O problema era que as divisões não fornecem valor semântico, e foi bastante difícil determinar a intenção dessas divisões. Felizmente HTML5 introduziu novos elementos estruturalmente baseados, incluindo os elementos `<header>`, `<nav>`, `<article>`, `<section>`, `<aside>` e `<footer>`.

Todos esses novos elementos visam dar sentido à organização das páginas e melhorar a semântica estrutural. Todos eles são elementos de nível do bloco e não têm nenhuma posição ou estilo implícito. Além disso, todos esses elementos podem ser usados várias vezes por página, desde que cada uso reflita o significado semântico apropriado.

Vamos dar uma olhada.

XXXIMAGEM

### Cabeçalho

O elemento `<header>`, é usado para identificar o topo de uma página, artigo, secção ou outro segmento de uma página. Em geral, o elemento `<cabeçalho>` pode incluir cabeçalho, texto introdutório e até navegação.

XXXIMAGEM

### `<header>` vs. `<head>` vs. `<h1>` através `<h6>` elementos

É fácil confundir o elemento `<header>` com o elemento `<head>` ou os elementos do título, `<h1>` a `<h6>`. Todos eles têm diferentes significados semânticos e devem ser usados de acordo com seus significados.

O elemento `<header>` é um elemento estrutural que descreve o cabeçalho de um segmento de uma página. É dentro do elemento `<body>`.

O elemento `<head>` não é exibido numa página e é usado para descrever metadados, incluindo o título do documento e links para arquivos externos. Cai diretamente no elemento `<html>`.

### Navegação

O elemento `<nav>` identifica uma secção de principais links de navegação numa página. O elemento `<nav>` deve ser reservado somente para secções de navegação primárias, como a navegação global, um índice de conteúdo, links anteriores / próximos ou outros grupos de links de navegação dignos de nota.

Mais comum, os links incluídos no elemento `<nav>` serão vinculados a outras páginas dentro do mesmo site ou a partes da mesma página da Web. Diversos links únicos não devem ser envolvidos dentro do elemento `<nav>`; eles devem usar o elemento âncora, `<a>`, e o elemento âncora sozinho.


XXXIMAGEM


### Artigo









