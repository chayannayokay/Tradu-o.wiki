### Lição 1
# Construindo a tua primeira página web
Se conseguir, imagine como era antes da invenção da Internet. Os Websites não existiam, e os livros, impressos em papel, eram a principal fonte de informação. Foi preciso um esforço considerável, e leitura, para encontrar a informação exata que se procurava.

Hoje pode abrir-se um navegador da Web, ir para o seu motor de busca de escolha e procurar. Qualquer informação que se possa imaginar recai na ponta dos dedos. E é provável que alguém em algum lugar tenha construído um site com a sua busca exata em mente.

Dentro deste livro, vou mostrar-lhe como construir os seus próprios sites usando as duas linguagens de computador mais dominantes - HTML e CSS.

Antes de começar a aprender a construir sites com HTML e CSS, é importante compreender as diferenças entre os dois idiomas, a sintaxe de cada idioma e algumas terminologias comuns.

# Visão geral semântica

Então, o que é exatamente a visão geral semântica? A semântica no HTML é a prática de dar conteúdo no significado e estrutura da página usando o elemento apropriado. O código semântico descreve o valor do conteúdo numa página, independentemente do estilo ou aparência desse conteúdo. Existem vários benefícios para o uso de elementos semânticos, incluindo a habilitação de computadores, leitores de tela, mecanismos de busca e outros dispositivos para ler e entender o conteúdo numa página da Web. Além disso, o HTML semântico é mais fácil de gerenciar e trabalhar, pois mostra claramente o que cada conteúdo é sobre.

À medida que novos elementos são introduzidos, falaremos sobre o que realmente significam e o tipo de conteúdo que melhor representam. Antes de fazer isso, no entanto, vejamos dois elementos - `<div>`s e `<span>`s - que na verdade não possuem nenhum valor semântico. Eles existem apenas para fins de estilo.

# Identificando divisões e espaços

Divisões, ou `<div>`s, e `<span>`s são elementos HTML que atuam exclusivamente para fins de estilo. Como recipientes genéricos, eles não possuem nenhum significado abrangente ou valor semântico. Os parágrafos são semânticos em que o conteúdo enrolado dentro de um elemento `<p>` é conhecido e entendido como um parágrafo. `<div>`s e `<span>`s não possuem tal significado e são simplesmente recipientes.

### Bloco vs elementos em linha

A maioria dos elementos são elementos de nível em bloco ou em linha. Qual é a diferença?

Os elementos de nível de bloco começam numa nova linha, empilhando um em cima do outro e ocupando qualquer largura disponível. Os elementos de nível de bloco podem ser aninhados um ao outro e podem envolver elementos de nível interno. Veremos, com maior frequência, elementos de nível de bloco usados para partes maiores de conteúdo, como parágrafos.

Os elementos de nível interno não começam numa nova linha. Eles caem no fluxo normal de um documento, alinhando-se um após o outro e apenas mantêm a largura de seu conteúdo. Os elementos de nível interno podem ser aninhados um ao outro, no entanto, eles não podem conter elementos de nível de bloco. Nós geralmente vemos elementos de nível interno com partes menores de conteúdo, como algumas palavras.



Ambos `<div>`s e `<span>`s, são extremamente valiosos ao construir um site na medida em que eles nos dão a capacidade de aplicar estilos direcionados a um conjunto de conteúdo contido.

Um `<div>` é um elemento de nível de bloco que é comumente usado para identificar grandes agrupamentos de conteúdo e que ajuda a criar o layout e o design de uma página web. A `<span>`, por outro lado, é um elemento de nível interno comumente usado para identificar agrupamentos menores de texto dentro de um elemento de nível de bloco.

Normalmente, vemos `<div>`s e `<span>`s com atributos de classe ou id para fins de estilo. Escolher um valor de atributo de classe ou id, ou nome, requer um pouco de cuidado. Queremos escolher um valor que se refira ao conteúdo de um elemento, não necessariamente a aparência de um elemento.

Por exemplo, se tivermos um `<div>` com um fundo laranja que contenha links de social media, o nosso primeiro pensamento pode ser dar ao `<div>` um valor de classe laranja. O que acontece se esse fundo laranja for mais tarde mudado para azul? Ter um valor de classe laranja já não faz sentido. Uma escolha mais sensata para um valor de classe seria social, pois pertence ao conteúdo do `<div>`, e não ao estilo.



