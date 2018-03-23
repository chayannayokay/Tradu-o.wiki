# Adicionar media

Navegamos na Internet em busca de conteúdo interessante e informativo, que normalmente encontramos na forma de texto simples. Para acompanhar esse texto sem formatação, o HTML oferece maneiras de incorporar rich media na forma de imagens, faixas de áudio e vídeos, além de incorporar conteúdo de outra página da Web na forma de um quadro embutido.

A capacidade de incluir imagens, faixas de áudio, vídeos e quadros inline em sites já existe há algum tempo. O suporte do browser para imagens e quadros embutidos geralmente tem sido muito bom. E enquanto a capacidade de adicionar faixas de áudio e vídeos a um site já existe há anos, o processo tem sido bastante complicado. Felizmente, esse processo melhorou e ficou muito mais fácil com o suporte direto do HTML.

Hoje, podemos usar livremente imagens, áudio, vídeo e quadros inline, sabendo que esse conteúdo é compatível com todos os principais browsers.

## Adicionar Imagens

Para adicionar imagens a uma página, usamos o elemento `<img>` inline. O elemento `<img>` é um elemento autocontido ou vazio, o que significa que ele não envolve nenhum outro conteúdo e existe como uma única tag. Para que o elemento `<img>` funcione, um atributo src e um valor devem ser incluídos para especificar a origem da imagem. O valor do atributo src é um URL, geralmente relativo ao servidor em que um site está hospedado.

Em conjunto com o atributo src, o atributo alt (texto alternativo), que descreve o conteúdo de uma imagem, deve ser aplicado. O valor do atributo alt é captado pelos mecanismos de pesquisa e tecnologias assistivas para ajudar a transmitir o propósito de uma imagem. O texto alt será exibido no lugar da imagem se, por algum motivo, a imagem não estiver disponível.

`<img src="dog.jpg" alt="A black, brown, and white dog wearing a kerchief">`

### Adicionar Demo de Imagens

XXXIMAGEM

### ￼ Formatos de imagem suportados

As imagens vêm numa variedade de formatos de arquivo diferentes, e cada browser pode suportar (ou não suportar) diferentes formatos. Em geral, os formatos mais aceites online são gif, jpg e png. Destes, os formatos mais utilizados hoje são jpg e png. O formato jpg fornece imagens de qualidade com alta contagem de cores, mantendo um tamanho de arquivo decente, ideal para tempos de carregamento mais rápidos. O formato PNG é ótimo para imagens com transparências ou baixa contagem de cores. No geral vemos imagens jpg usadas para fotografias e imagens png usadas para ícones ou padrões de fundo.

### Dimensão de imagens

É importante identificar o tamanho de uma imagem para informar ao browser o tamanho da imagem antes que a página seja carregada, assim o browser pode reservar espaço para a imagem e renderizar a página mais rapidamente. Existem algumas maneiras diferentes de dimensionar imagens para que funcionem bem numa página. Uma opção é usar os atributos width e height diretamente na tag `<img>` em HTML.

Além disso, as imagens podem ser dimensionadas usando as propriedades width e height em CSS. Quando os atributos HTML e as propriedades CSS são usados, os atributos CSS terão precedência sobre os atributos HTML.

Especificar uma largura ou altura fará com que a outra dimensão se ajuste automaticamente para manter a proporção da imagem. Por exemplo, se quisermos que uma imagem tenha 200 pixels de altura, mas se preocupe menos com o tamanho dela, podemos definir a altura como 200 pixels e a largura da imagem será ajustada de acordo. Definir a largura e a altura também funcionará, no entanto isso pode quebrar a proporção de uma imagem, fazendo com que ela pareça distorcida.

`img {`

  `height: 200px;`

  `width: 200px;`

`}`

### Dimensão de imagens Demo

XXXIMAGEM

Embora o uso dos atributos de largura e altura diretamente em HTML forneça algum valor semântico, observando o tamanho original de uma imagem, pode ser difícil gerir várias imagens que precisam de ser do mesmo tamanho. Neste evento, é prática comum usar o CSS para redimensionar as imagens.

### Posicionamento de Imagens

Podemos usar várias abordagens diferentes para posicionar imagens numa página da web. Por padrão, as imagens são posicionadas como elementos de nível inline, no entanto as suas posições podem ser alteradas usando CSS, especificamente as propriedades float, display e box model, incluindo preenchimento, borda e margem.

### Imagens de posicionamento inline

O elemento `<img>` é, por padrão um elemento de nível in-line. Adicionar uma imagem sem estilos a uma página posicionará essa imagem na mesma linha do conteúdo que a envolve. Além disso, a altura da linha na qual uma imagem aparece será alterada para corresponder à altura da imagem, o que pode criar grandes intervalos verticais nessa linha.

`<p>Gatsby is a black, brown, and white hound mix puppy who loves howling at fire trucks and collecting belly rubs. <img src="dog.jpg" alt="A black, brown, and white dog wearing a kerchief"> Although he spends most of his time sleeping he is also quick to chase any birds who enter his vision.</p>`

### Imagens de posicionamento inline Demo

XXXIMAGEM

Deixar imagens intocadas no seu posicionamento padrão não é muito comum. Mais frequentemente do que não, as imagens são exibidas como elementos de nível do bloco ou flutuam para um lado.

### Bloquear imagens de posicionamento

Adicionar a propriedade de exibição a uma imagem e definir o seu valor para bloquear força a imagem a ser um elemento de nível do bloco. Isso faz com que a imagem apareça na sua própria linha, permitindo que o conteúdo ao redor seja posicionado acima e abaixo da imagem.

`img {`

  `display: block;`

`}`

### Bloquear imagens de posicionamento Demo

XXXIMAGEM

### Posicionar imagens Flush Esquerda ou Direita

Às vezes, exibir uma imagem como inline ou block, ou talvez inline-block, não é o ideal. Podemos querer que a imagem apareça à esquerda ou à direita do elemento que a contém, enquanto todos os outros conteúdos envolvem a imagem conforme necessário. Para fazer isso, usamos a propriedade float com um valor de esquerda ou direita.

Lembrando-nos da Lição 5, “Posicionando Conteúdo”, lembramos que a propriedade float foi originalmente planeada para posicionar imagens à esquerda ou à direita de um elemento contido. Agora vamos usá-lo para esse propósito original.

Flutuar uma imagem é um começo, no entanto todos os outros conteúdos serão alinhados diretamente contra ele. Para fornecer espaço em torno de uma imagem, usaremos a propriedade de margem. Além disso, podemos usar as propriedades de preenchimento, borda e plano de fundo para criar um quadro para a imagem.

`img {`

  `background: #eaeaed;`

  `border: 1px solid #9799a7;`

  `float: right;`

  `margin: 8px 0 0 20px;`

  `padding: 4px;`

`}`

### Demonstração de imagens flutuantes

XXXIMAGEM

### Quando usar um elemento de imagem vs uma imagem de plano de fundo

Existem duas maneiras principais de adicionar imagens a uma página web. Uma maneira como abordado aqui, é usar o elemento `<img>` dentro do HTML. Outra maneira é usar a propriedade background ou background-view dentro do CSS para atribuir uma imagem de fundo a um elemento. Qualquer opção fará o trabalho, no entanto cada um deles tem casos de uso específicos.

O elemento `<img>` dentro de HTML é a opção preferida quando a imagem que está a ser usada contém valor semântico e o seu conteúdo é relevante para o conteúdo da página.

A propriedade background ou background-image dentro do CSS é a opção preferida quando a imagem usada é parte do design ou da interface do utilizador da página. Como tal, não é diretamente relevante para o conteúdo da página.

O elemento `<img>` é bastante popular, quando foi originalmente adicionado à especificação HTML, alterou para sempre a forma como os sites foram construídos.

## Na prática

Agora que sabemos como adicionar e posicionar imagens numa página, vamos ver o no site da Conferência de estilos e ver onde podemos adicionar algumas imagens.

1. Vamos começar por adicionar algumas imagens à nossa página inicial. Especificamente, adicionaremos uma imagem em cada uma das seções do teaser, promovendo algumas das nossas páginas.

Antes de entrarmos no código, vamos criar uma nova pasta chamada "imagens" na nossa pasta "assets". Em seguida, na pasta "images", vamos criar outra pasta chamada "home" especificamente para as imagens da nossa home page. Dentro da pasta "home", adicionaremos três imagens: speakers.jpg, schedule.jpg e venue.jpg.

Em seguida, dentro do nosso arquivo index.html, cada seção de teaser tem um elemento `<a>` envolvendo um elemento `<h3>` e um elemento `<h5>`. Vamos mover o elemento `<h5>` acima do elemento `<a>` e substituí-lo por um elemento `<img>`. O valor do atributo src para cada elemento `<img>` corresponderá à estrutura da pasta e ao nome do arquivo que configuramos, e o valor do atributo alt descreverá o conteúdo de cada imagem.

O HTML do nosso primeiro teaser, para a página de palestrantes, ficará assim:

`<section class="teaser col-1-3">`

  `<h5>Speakers</h5>`

  `<a href="speakers.html">`

    `<img src="assets/images/home/speakers.jpg" alt="Professional Speaker">`

    `<h3>World-Class Speakers</h3>`

  `</a>`

  `<p>Joining us from all around the world are over twenty fantastic speakers, here to share their stories.</p>`

`</section>`

Vamos continuar com esse padrão para os teasers da página "Agenda" e "Local" também.

2. Agora que adicionamos algumas imagens à nossa página inicial, precisamos de limpar um pouco os seus estilos e garantir que eles se encaixem corretamente no layout da nossa página.

Como as imagens são elementos de nível in-line por padrão, vamos mudar as nossas imagens nas seções de teaser para elementos de nível do bloco. Vamos também definir a sua largura máxima para 100% para garantir que eles não excedam a largura das suas respectivas colunas. Alterar esse valor de largura é importante, pois permite que as imagens sejam ajustadas com a largura das colunas, conforme necessário.

Por fim, vamos arredondar os cantos das imagens e aplicar 22 pixels de margem inferior às imagens, proporcionando um pouco de espaço para respirar.

Depois que adicionarmos esses novos estilos aos estilos de página inicial existentes (usando a classe teaser como um seletor de qualificação para os elementos `<img>`), o nosso CSS ficará assim:

`.teaser img {`

  `border-radius: 5px;`

  `display: block;`

  `margin-bottom: 22px;`

  `max-width: 100%`

`}`

3. Em seguida, vamos adicionar imagens de todos os palestrantes à página de palestrantes. Começaremos por criar uma pasta "speakers" dentro da pasta "images" e colocar as imagens de todos os palestrantes.

No arquivo speakers.html, vamos adicionar um elemento `<img>` em cada um dos elementos `<aside>` de informações do palestrante. Vamos colocar cada elemento `<img>` dentro do elemento `<div>` com o valor de atributo de classe de info-falante, logo acima do elemento `<ul>`.

O valor do atributo src de cada imagem corresponderá à pasta "speakers" que configuramos e ao nome do palestrante, o valor do atributo alt será o nome do palestrante.

O elemento `<aside>` como palestrante, ficará assim:

`<aside class="col-1-3">`

  `<div class="speaker-info">`

    `<img src="assets/images/speakers/shay-howe.jpg" alt="Shay Howe">`
    
    `<ul>`

      `<li><a href="https://twitter.com/shayhowe">@shayhowe</a></li>`

      `<li><a href="http://learn.shayhowe.com/">learn.shayhowe.com</a></li>`

    `</ul>`

  `</div>`

`</aside>`

Esse mesmo padrão para adicionar uma imagem deve ser aplicado a todos os outros oradores.

4. Como fizemos com as imagens na nossa página inicial, queremos aplicar alguns estilos às imagens na página "Palestrantes".

Vamos começar por aplicar a propriedade border-radius com um valor de 50%, transformando as nossas imagens em círculos. A partir daí, vamos definir uma altura fixa de 130 pixels para cada imagem e defini-las para serem alinhadas verticalmente ao topo da linha em que elas estão.

Com a altura e o alinhamento vertical no lugar, vamos aplicar margens verticais às imagens. Usando uma margem negativa de 66 pixels na parte superior das imagens, vamos puxá-las um pouco para fora do elemento `<aside>` e torná-las centralizadas verticalmente com a borda superior do elemento `<div>` com um valor de atributo de classe de alto-falante info. Em seguida, aplicar uma margem de 22 pixels na parte inferior da imagem fornece espaço entre a imagem e o elemento `<ul>` abaixo dela.

Quando adicionamos esses novos estilos aos nossos estilos de página de palestrantes existentes (usando a classe speaker-info como um seletor de qualificação para os elementos `<img>`), o nosso CSS ficará assim:

`.speaker-info img {`

  `border-radius: 50%;`

  `height: 130px;`

  `margin: -66px 0 22px 0;`

  `vertical-align: top;`

`}`

5. Como estamos a usar uma margem negativa agressiva no elemento `<img>` dentro do elemento `<div>` com um valor de atributo de classe de info de alto-falante, precisamos de remover o preenchimento na parte superior do elemento `<div>`.

Anteriormente, estávamos a usar a propriedade padding com um valor de 22px 0, colocando 22 pixels de preenchimento na parte superior e inferior e 0 pixel de preenchimento à esquerda e à direita do elemento `<div>`. Vamos trocar essa propriedade pelo valor da propriedade padding-bottom, já que esse é o único preenchimento que precisamos identificar e usar um valor de 22 pixels.

O novo conjunto de regras da classe de alto-falante é assim:

`.speaker-info {`

  `border: 1px solid #dfe2e5;`

  `border-radius: 5px;`

  `margin-top: 88px;`

  `padding-bottom: 22px;`

  `text-align: center;`

`}`


Agora, tanto a nossa casa como a das nossas palestrantes estão muito bonitas.







