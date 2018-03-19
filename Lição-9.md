# Adicionando mídia

Navegamos na Internet em busca de conteúdo interessante e informativo, que geralmente encontramos na forma de texto simples. Para acompanhar este texto simples, o HTML fornece formas de incorporar rich media na forma de imagens, faixas de áudio e vídeos, bem como para incorporar conteúdo de outra página da web sob a forma de um quadro em linha.

A capacidade de incluir imagens, faixas de áudio, vídeos e quadros internos nos sites já existe há algum tempo. O suporte do browser para imagens e quadros em linha geralmente foi bastante bom. E enquanto a capacidade de adicionar faixas de áudio e vídeos a um site existe há anos, o processo foi bastante difícil. Felizmente, esse processo melhorou e é muito mais fácil com o suporte diretamente do HTML.

Hoje, podemos usar livremente imagens, áudio, vídeo e frames inline sabendo que esse conteúdo é suportado em todos os principais browsers.

## Adicionar imagens

Para adicionar imagens a uma página, usamos o elemento `<img>` inline. O elemento `<img>` é um elemento auto-contendo, ou vazio, o que significa que ele não envolve qualquer outro conteúdo e existe como uma única tag. Para que o elemento `<img>` funcione, um atributo src e valor devem ser incluídos para especificar a origem da imagem. O valor do atributo src é um URL, geralmente relativo ao servidor onde o site está hospedado.

Em conjunto com o atributo src, o atributo alt (texto alternativo), que descreve o conteúdo de uma imagem, deve ser aplicado. O valor do atributo alt é apanhado pelos motores de busca e tecnologias assistivas para ajudar a transmitir a finalidade de uma imagem. O texto alt será exibido no lugar da imagem se, por algum motivo, a imagem não estiver disponível.

XXXIMAGEM

### Adicionar imagem Demo

XXXIMAGEM

### Formatos de imagem suportados

As imagens vêm numa variedade de diferentes formatos de arquivo, e cada browser pode suportar (ou não suportar) formatos diferentes. Em geral, os formatos suportados mais comuns on-line são imagens gif, jpg e png. Destes, os formatos mais utilizados atualmente são jpg e png. O formato jpg fornece imagens de qualidade com altas pontuações de cores, mantendo um tamanho de arquivo decente, ideal para tempos de carregamento mais rápidos. O formato png é ótimo para imagens com transparências ou baixas contagens de cores. Nós geralmente vemos imagens de jpg usadas para fotografias e imagens png usadas para ícones ou padrões de fundo.

### Dimensão das imagens

É importante identificar o tamanho de uma imagem para indicar ao browser quão grande a imagem deve ser antes da página mesmo carregar, assim, o navegador pode reservar espaço para a imagem e renderizar a página mais rapidamente. Existem algumas maneiras diferentes de dimensionar as imagens para que elas funcionem bem numa página. Uma opção é usar os atributos de largura e altura diretamente na tag `<img>` em HTML.

Além disso, as imagens podem ser dimensionadas usando as propriedades de largura e altura em CSS. Quando os atributos HTML e as propriedades CSS são usados, os atributos CSS terão precedência sobre os atributos HTML.

Especificar uma largura ou altura fará com que a outra dimensão se ajuste automaticamente para manter a relação de aspecto da imagem. Como um exemplo, se queremos que uma imagem seja de 200 pixels de altura, mas é menos especificamente preocupada com a amplitude, podemos ajustar a altura para 200 pixels e a largura da imagem será ajustada de acordo. Definir uma largura e altura também funcionará, no entanto, fazê-lo pode quebrar a relação de aspecto de uma imagem, fazendo com que ela pareça distorcida.

XXXIMAGEM

### Dimensão das imagens Demo

XXXIMAGEM

Ao usar os atributos de largura e altura diretamente em HTML fornece algum valor semântico, observando o tamanho original da imagem, pode ser difícil gerir as inúmeras imagens que precisam de ser do mesmo tamanho. Neste caso, é prática comum usar CSS para redimensionar as imagens.

### Posicionar imagens

Podemos usar várias abordagens diferentes para posicionar imagens numa página web. Por padrão, as imagens são posicionadas como elementos em nível de linha, no entanto, as suas posições podem ser alteradas usando CSS, especificamente o flutuador, a exibição e as propriedades do modelo de caixa, incluindo preenchimento, borda e margem.

### Imagens de Posicionamento Inline

O elemento `<img>` é, por padrão, um elemento de nível in-line. Adicionar uma imagem sem estilos a uma página colocará essa imagem na mesma linha que o conteúdo que a rodeia. Além disso, a altura da linha em que uma imagem aparece será alterada para coincidir com a altura da imagem, o que pode criar grandes lacunas verticais dentro dessa linha.

XXXIMAGEM

### Imagens de Posicionamento Inline Demo

XXXIMAGEM

Deixar imagens intactas no seu posicionamento padrão não é muito comum. Na maioria das vezes, as imagens são exibidas como elementos de nível do bloco ou flutuam para um lado.

### Bloquear posicionamento de imagens 

Adicionar a propriedade de exibição a uma imagem e definir o seu valor para bloquear força a imagem a ser um elemento de nível do bloco. Isso faz com que a imagem apareça na sua própria linha, permitindo que o conteúdo circundante seja posicionado acima e abaixo da imagem.

XXXIMAGEM

### Bloquear posicionamento de imagens Demo

XXXIMAGEM

### Posicionar imagens Eliminar, Esquerda ou Direita

Às vezes, exibir uma imagem como inline ou block, ou talvez até mesmo inline-block, não é ideal. Podemos querer que a imagem apareça no lado esquerdo ou direito do seu elemento contendo, enquanto todo o outro conteúdo envolve a imagem, conforme necessário. Para fazer isso, usamos a propriedade flutuante com um valor de esquerda ou direita.

Lembrando de volta à Lição 5, "Posicionando Conteúdo", lembramos que a propriedade flutuante foi originalmente destinada a posicionar as imagens à esquerda ou à direita de um elemento contendo. Agora, vamos usá-lo para esse propósito original.

Flutuar uma imagem é um começo, no entanto, todos os outros conteúdos serão alinhados diretamente contra ele. Para fornecer espaço em torno de uma imagem, usaremos a propriedade de margem. Além disso, podemos usar as propriedades de preenchimento, borda e fundo para criar um quadro para a imagem, se desejar.

XXXIMAGEM

### Demonstração de imagens flutuantes

XXXIMAGEM

### Quando usar um elemento de imagem vs uma imagem de plano de fundo

Existem duas formas principais de adicionar imagens a uma página Web. Uma maneira, como abordada aqui, é usar o elemento `<img>` dentro do HTML. Outra maneira é usar a propriedade background ou imagem de fundo dentro do CSS para atribuir uma imagem de fundo a um elemento. Qualquer uma das opções fará o trabalho, no entanto, eles têm casos de uso específico.

O elemento `<img>` no HTML é a opção preferida quando a imagem que está a ser usada contém o valor semântico e o seu conteúdo é relevante para o conteúdo da página.

A propriedade de plano de fundo ou imagem de plano de fundo dentro de CSS é a opção preferida quando a imagem que está a ser usada faz parte do design ou da interface do utilizdor da página. Como tal, não é diretamente relevante para o conteúdo da página.

O elemento `<img>` é bastante popular e, quando foi originalmente adicionado à especificação HTML, mudou para sempre a forma como os sites foram criados.

## Na prática

Agora que sabemos como adicionar e posicionar imagens numa página, vamos ver o no nosso site da Conferência Styles e ver onde podemos adicionar algumas imagens.

1. Vamos começar a adicionar algumas imagens à nossa página inicial. Especificamente, adicionaremos uma imagem dentro de cada uma das secções do teaser promovendo algumas das nossas páginas.

Antes de entrar no código, vamos criar uma nova pasta chamada "imagens" dentro da nossa pasta "ativos". Então, dentro da pasta "imagens", vamos criar uma outra pasta chamada "casa" especificamente para as nossas imagens da página inicial. Dentro da pasta "casa", adicionaremos três imagens: speakers.jpg, schedule.jpg e venue.jpg. (Para referência, essas imagens podem ser baixadas dentro de um arquivo zip.)

Então, dentro do nosso arquivo index.html, cada secção de teaser tem um elemento `<a>` envolvendo um elemento `<h3>` e um `<h5>`. Vamos mover o elemento `<h5>` acima do elemento `<a>` e substituí-lo por um elemento `<img>`. O valor do atributo src para cada elemento `<img>` corresponderá à estrutura da pasta e ao nome do arquivo que configuramos, e o valor do atributo alt descreverá o conteúdo de cada imagem.

O HTML para o nosso primeiro provocador, para a página Speakers, ficará assim:

XXXIMAGEM

Continuemos com este padrão para ambos os teasers da página Schedule e Venue.

2. Agora que adicionamos algumas imagens à nossa página inicial, precisamos limpar os seus estilos um pouco e garantir que eles se encaixem corretamente no layout da nossa página.

Como as imagens são elementos de nível interno por padrão, alteremos as nossas imagens dentro das secções do teaser para elementos de nível do bloco. Vamos também definir a sua largura máxima para 100% para garantir que não excedam a largura de suas respectivas colunas. Alterar esse valor de largura é importante porque permite que as nossas imagens se ajustem com a largura das colunas conforme necessário.

Por fim, rodemos os cantos das imagens levemente e apliquemos 22 pixels de margem inferior para as imagens, proporcionando uma pequena sala de respiração.

Uma vez que adicionamos estes novos estilos aos nossos estilos de página inicial existentes (usando a classe teaser como seletor qualificado para os elementos `<img>`), nosso CSS será assim:

XXXIMAGEM

3. Em seguida, vamos adicionar imagens de todos os alto-falantes na página Alto-falantes. Começaremos por criar uma pasta "alto-falantes" dentro da nossa pasta "imagens" e colocando imagens de todos os alto-falantes lá.

Dentro do arquivo speakers.html, vamos adicionar um elemento `<img>` dentro de cada elemento do `<speaker>` `<aside>`. Coloque cada elemento `<img>`dentro do elemento `<div>` com o valor do atributo da classe da informação do alto-falante, logo acima do elemento `<ul>`.

O valor de atributo src de cada imagem corresponderá à pasta "alto-falantes" que configuramos e ao nome do orador. O valor do atributo alt será o nome do orador.

O elemento `<de lado>`, como palestrante, ficará assim:

XXXIMAGEM

Este mesmo padrão para adicionar uma imagem deve ser aplicado a todos os outros alto-falantes.

4. Como fizemos com as imagens na nossa página inicial, queremos aplicar alguns estilos às imagens na página Alto-falantes.

Comecemos por aplicar a propriedade do limite do limite com um valor de 50%, transformando as nossas imagens em círculos. A partir daí, vamos definir uma altura fixa de 130 pixels para cada imagem e configurá-los para alinharmos verticalmente até o topo da linha em que residem.

Com a altura e o alinhamento vertical no lugar, apliquemos margens verticais às imagens. Usando uma margem negativa de 66 pixels na parte superior das imagens, separaremos ligeiramente do elemento `<aside>` e as tornamos centradas verticalmente com a margem superior do elemento `<div>` com um valor de atributo de classe do alto-falante. Então, aplicar uma margem de 22 pixels na parte inferior da imagem fornece espaço entre a imagem e o elemento `<ul>` abaixo dela.

Quando adicionamos esses novos estilos aos nossos estilos de página de alto-falantes existentes (usando a classe de informações de alto-falante como seletor qualificado para os elementos `<img>`), nosso CSS será assim:

XXXIMAGEM

5. Uma vez que estamos usando uma margem negativa agressiva no elemento `<img>` dentro do elemento `<div>` com um valor de atributo de classe da informação do alto-falante, precisamos remover o preenchimento na parte superior desse elemento `<div>`.

Anteriormente, estávamos a usar a propriedade padding com um valor de 22px, colocando assim 22 pixels de preenchimento na parte superior e inferior e 0 pixels de preenchimento à esquerda e à direita do elemento `<div>`. Vamos trocar essa propriedade e valorizar a propriedade do preenchimento, já que é o único preenchimento que precisamos identificar e usar um valor de 22 pixels.

O novo conjunto de regras de classe de alto-falante parece:

XXXIMAGEM

Agora, nossas páginas de casa e orador estão muito bem afiadas.

XXXIMAGEM

XXXIMAGEM

## Adicionar áudio

O HTML5 fornece uma maneira rápida e fácil de adicionar arquivos de áudio a um site por meio do elemento `<audio>`. Tal como acontece com o elemento `<img>`, o elemento `<audio>` aceita um URL de origem especificado pelo atributo src. Ao contrário do elemento `<img>`, porém, o elemento `<audio>` requer tags de abertura e de fechO, que discutiremos em breve.

XXXIMAGEM

### Atributos de áudio

Vários outros atributos podem acompanhar o atributo src no elemento `<audio>`, os mais populares incluem reprodução automática, controles, loop e pré-carregamento.

Os atributos de reprodução automática, controles e loop são atributos booleanos. Como atributos booleanos, eles não exigem um valor declarado. Em vez disso, quando cada um está presente no elemento `<audio>`, o seu valor será definido como verdadeiro e o elemento `<audio>` se comportará de acordo.

Por padrão, o elemento `<audio>` não é exibido numa página. Se o atributo booleano de reprodução automática estiver presente no elemento `<audio>`, nada aparecerá na página, mas o arquivo de áudio será executado automaticamente após o carregamento.

XXXIMAGEM

Para exibir o elemento `<audio>` numa página, o atributo booleano dos controles é necessário. Quando é aplicado ao elemento `<audio>`, o atributo booleano dos controles exibirá os controles de áudio padrão de um browser, incluindo controles de reprodução e pausa, busca e volume.

XXXIMAGEM

### Atributos de áudio Demo

XXXSOM

Quando presente no elemento `<audio>`, o atributo booleano do loop fará com que um arquivo de áudio seja repetido continuamente, do início ao fim.

Por fim, o atributo de pré-carga para o elemento `<audio>` ajuda a identificar quais, se houver, informações sobre o arquivo de áudio que devem ser carregadas antes do clipe ser reproduzido. Ele aceita três valores: nenhum, automático e metadados. O valor none não irá pré-carregar qualquer informação sobre um arquivo de áudio, enquanto o valor automático irá pré-carregar todas as informações sobre um arquivo de áudio. O valor dos metadados fica entre valores independentes e auto, já que irá pré-carregar qualquer informação de metadados disponível sobre um arquivo de áudio, como o comprimento do clipe, mas não todas as informações.

Quando o atributo de pré-carga não está presente no elemento `<audio>`, todas as informações sobre um arquivo de áudio são carregadas, como se o valor fosse definido como automático. Por esse motivo, usar o atributo de pré-carga com um valor de metadados ou nenhum é uma boa ideia quando um arquivo de áudio não é essencial para uma página. Isso ajudará a economizar largura de banda e permitir que as páginas sejam carregadas mais rapidamente.

### Fallbacks de Áudio e Fontes Múltiplas

No momento, diferentes browsers suportam diferentes formatos de arquivos de áudio, sendo os três mais populares ogg, mp3 e wav. Para obter o melhor suporte para o browser, precisamos de usar um punhado de recursos de áudio, que serão incluídos nas tags de abertura e fecho de um elemento `<audio>`.

Para começar, removeremos o atributo src do elemento `<audio>`. Em vez disso, usaremos o elemento `<source>`, com um atributo src, junto dentro do elemento `<audio>` para definir uma nova fonte.

Usando um elemento `<source>` e um atributo src para cada formato de arquivo, podemos listar um formato de arquivo de áudio após o outro. Usaremos o atributo de tipo para ajudar rapidamente o browser a identificar quais tipos de áudio estão disponíveis. Quando um browser reconhece um formato de arquivo de áudio, ele irá carregar esse arquivo e ignorar todos os outros.

Como foi introduzido no HTML5, alguns browsers podem não suportar o elemento `<audio>`. Nesse caso, podemos fornecer um link para baixar o arquivo de áudio após qualquer elemento `<fonte>` no elemento `<audio>`.

XXXIMAGEM

Para rever o código anterior, o elemento `<audio>` inclui o atributo booleano dos controles para garantir que o player de áudio seja exibido nos browsers que suportam o elemento. O elemento `<audio>` não inclui um atributo src e, em vez disso, envolve três elementos diferentes `<fonte>`. Cada elemento `<source>` inclui um atributo src que faz referência a um formato de arquivo de áudio diferente e um atributo de tipo para identificar o formato do arquivo de áudio. Como último recurso, se um browser não reconhecer nenhum dos formatos de arquivos de áudio, será exibido o link de âncora para fazer download do elemento.

Além do elemento `<audio>`, o HTML5 também introduziu o elemento `<video>`, que partilha algumas semelhanças com o elemento `<audio>`.

## Adicionar Vídeo









































