# Conhecendo o CSS

CSS é uma linguagem complexa que desempenha um pouco de poder.

Isso permite-nos adicionar um layout e um design às nossas páginas, e isso permite-nos compartilhar esses estilos de elemento para elemento e de página para página. Antes de poder desbloquear todos os seus recursos, no entanto, existem alguns aspectos do idioma que devemos entender completamente.

Primeiro, é crucial saber exatamente como os estilos são renderizados. Especificamente, precisamos de saber como funcionam os diferentes tipos de seletores e como a ordem desses seletores pode afetar a forma como os nossos estilos são renderizados. Também devemos entender alguns valores de propriedade comuns que aparecem continuamente dentro do CSS, particularmente aqueles que lidam com cor e comprimento.

Procuremos sob o "capô" do CSS para ver exatamente o que acontece.

# A Cascata

Começaremos por mostrar exatamente como os estilos são renderizados, observando o que é conhecido como a cascata e estudando alguns exemplos da cascata em ação. Dentro do CSS, todos os estilos são apresentados em cascata a partir da parte superior de uma folha de estilos para a parte inferior, permitindo que outros estilos sejam adicionados ou substituídos à medida que a folha de estilo avança.

Por exemplo, digamos que selecionámos todos os elementos do parágrafo no topo da nossa folha de estilo e definimos a cor de fundo para laranja e seu tamanho de letra para 24 pixels. Em seguida, em direção à parte inferior da nossa folha de estilos, selecionámos todos os elementos do parágrafo novamente e definimos a cor do fundo como verde, como visto aqui.

`p {`

  `background: orange;`

  `font-size: 24px;`

`}`

`p {`

  `background: green;`

`}`

Como o seletor de parágrafo que define a cor de fundo para o verde vem após o seletor de parágrafo que define a cor de fundo para laranja, terá prioridade na cascata. Todos os parágrafos aparecerão com um fundo verde. O tamanho da letra permanecerá 24 pixels porque o seletor do segundo parágrafo não identificou um novo tamanho de fonte.

## Propriedades em cascata

A cascata também funciona com propriedades dentro de seletores individuais. Novamente, por exemplo, digamos que selecionámos todos os elementos do parágrafo e definimos a cor de fundo para a laranja. Então, diretamente abaixo da declaração de propriedade e valor de fundo laranja, adicionámos outra declaração de propriedade e valor definindo a cor do plano de fundo como verde, como visto aqui.

`p {`

  `background: orange;`

  `background: green;`

`}`

Como a declaração de cor de fundo verde vem após a declaração de cor de fundo laranja, ele irá anular o fundo laranja e, como antes, os nossos parágrafos aparecerão com um fundo verde.

Todos os estilos entrarão em cascata do topo da nossa folha de estilos para a parte inferior da nossa folha de estilo. Há, no entanto, momentos em que a cascata não funciona tão bem. Esses tempos ocorrem quando diferentes tipos de seletores são usados e a especificidade desses seletores quebra a cascata. Como iremos ver.

# Especificação de cálculo

Cada seletor em CSS tem um peso de especificidade. O peso de especificidade de um seletor, juntamente com a sua colocação na cascata, identifica como os seus estilos serão renderizados.

Na Lição 1, "Construindo a primeira página Web", falamos sobre três tipos diferentes de seletores: os seletores de tipo, classe e ID. Cada um desses seletores possui um peso de especificidade diferente.

O seletor de tipo tem o menor peso de especificidade e mantém um valor de ponto de 0-0-1. O seletor de classe possui um peso de especificidade média e possui um valor de ponto de 0-1-0. Por fim, o seletor ID possui um alto peso de especificidade e mantém um valor de ponto de 1-0-0. Como podemos ver, os pontos de especificidade são calculados usando três colunas. A primeira coluna conta com os seletores ID, a segunda coluna conta os seletores de classe e a terceira coluna conta com os seletores de tipos.

O que é importante observar aqui é que o seletor de ID tem um peso de especificidade maior do que o seletor de classe e o seletor de classe possui um peso de especificidade maior do que o seletor de tipos.

## Pontos de especificidade

Os pontos de especificidade são hifenizados intencionalmente, pois os seus valores não são calculados a partir de uma base de 10. Os seletores de classe não possuem um valor de ponto de 10, e os seletores de ID não possuem um valor de ponto de 100. Em vez disso, esses pontos devem ser lidos como 0 -1-0 e 1-0-0, respectivamente. Examinaremos mais de perto por que estes valores de ponto são divididos em hífen em breve, quando combinamos os seletores.

Quanto maior o peso de especificidade de um seletor, mais superioridade o seletor é dado quando ocorre um conflito de estilo. Por exemplo, se um elemento de parágrafo for selecionado usando um seletor de tipo num lugar e um seletor de ID noutro, o seletor de identificação terá precedência sobre o seletor de tipos, independentemente de onde o seletor de identificação aparecer na cascata.

### HTML

`<p id="food">...</p>`

### CSS

`#food {`

  `background: green;`

`}`

`p {`

  `background: orange;`

`}`

Aqui temos um elemento de parágrafo com um valor de atributo id de alimentos. Dentro do nosso CSS, esse parágrafo está  selecionado por dois tipos diferentes de seletores: seletor de tipo e um seletor ID. Embora o seletor de tipo venha após o seletor ID na cascata, o seletor ID tem precedência sobre o seletor de tipos porque possui um peso de especificidade superior; consequentemente, o parágrafo aparecerá com um fundo verde.

Os pesos de especificidade de diferentes tipos de seletores são incrivelmente importantes para lembrar. Às vezes, os estilos podem não aparecer nos elementos conforme o previsto, e as chances são de que os pesos de especificação dos nossos seletores estão a quebrar a cascata, portanto os nossos estilos não estão a aparecer corretamente.

Compreender como funciona a cascata e a especificidade é um enorme obstáculo, e continuaremos a abordar esse tópico. Por enquanto, vejamos como ser um pouco mais particular e intencional com os nossos seletores, combinando-os. Tenha em mente que, ao combinarmos os seletores, também mudaremos a sua especificidade.

# Combinando Seletores

Até agora, analisámos como usar diferentes tipos de seletores individualmente, mas também precisamos de saber como usar esses seletores juntos. Ao combinar os seletores, podemos ser mais específicos sobre qual elemento ou grupo de elementos gostaríamos de selecionar.

Por exemplo, digamos que queremos selecionar todos os elementos do parágrafo que residem dentro de um elemento com um valor de atributo de classe de hotdog e definir a cor de fundo para _marrom_. No entanto, se um desses parágrafos tiver o valor de atributo de classe da _mostarda_, queremos definir a cor de fundo para _amarelo_. O nosso HTML e CSS podem ser os seguintes:

### HTML

`<div class="hotdog">`

  `<p>...</p>`

  `<p>...</p>`

  `<p class="mustard">...</p>`

`</div> `

### CSS

`.hotdog p {`

  `background: brown;`

`}`

`.hotdog p.mustard {`

  `background: yellow;`

`}`

Quando os seletores são combinados, eles devem ser lidos da direita para a esquerda. O seletor mais distante à direita, diretamente antes do suporte de curvatura de abertura, é conhecido como o seletor de teclas. O seletor de teclas identifica exatamente em qual elemento os estilos serão aplicados. Qualquer seletor à esquerda do seletor de teclas servirá como um pré-qualificador.

O primeiro seletor combinado acima, .hotdog p, inclui dois seletores: uma classe e um seletor de tipos. Estes dois seletores são separados por um único espaço. O seletor de chave é um seletor de tipo que alinha os elementos do parágrafo. E porque este seletor de tipo é pré-qualificado com um seletor de classe de hotdog, o seletor combinado completo selecionará apenas elementos de parágrafo que residam dentro de um elemento com um valor de atributo de classe de hotdog.

O segundo seletor acima, .hotdog p.mustard, inclui três seletores: dois seletores de classe e um seletor de tipo. A única diferença entre o segundo seletor e o primeiro seletor é a adição do seletor de classe de mostarda ao final do seletor de tipo de parágrafo. Como o novo seletor de classe, mostarda, cai completamente à direita do seletor combinado, é o seletor de teclas e todos os seletores individuais que se apresentam antes que são agora os pré-qualificadores.

## Espaços dentro dos seletores

Dentro do seletor combinado anterior, .hotdog p.mustard, há um espaço entre o seletor de classe hotdog e o seletor de tipo de parágrafo, mas não entre o seletor de tipo de parágrafo e o seletor de classe de mostarda. O uso e omissão de espaços faz uma grande diferença em seletores.

Uma vez que não há um espaço entre o seletor de tipo de parágrafo e o seletor da classe de mostarda, o que significa que o seletor selecionará somente os elementos do parágrafo com a classe de mostarda. Se o seletor de tipo de parágrafo fosse removido e o seletor de classe de mostarda tivesse espaços em ambos os lados, selecionaria qualquer elemento com a classe de mostarda e não apenas parágrafos.

A melhor prática é não prefixar um seletor de classe com um seletor de tipos. Geralmente, queremos selecionar qualquer elemento com uma determinada classe, não apenas um tipo de elemento. E seguindo esta prática recomendada, nosso novo seletor combinado seria melhor como .hotdog .mustard.
