# Formulários de construção

Os formulários são uma parte essencial da Internet, pois fornecem uma maneira para os sites capturar informações dos utilizadores e processar solicitações e oferecem controles para quase todos os usos imagináveis de um aplicativo. Através de controles ou campos, os formulários podem solicitar uma pequena quantidade de informações - muitas vezes uma consulta de pesquisa ou um nome de utilizador e senha ou uma grande quantidade de informações, talvez informações de envio e cobrança ou um aplicativo de trabalho inteiro.

Precisamos de saber como criar formulários para adquirir a entrada do utilizador. Nesta lição, vamos discutir como usar o HTML para marcar um formulário, quais os elementos a usar para capturar diferentes tipos de dados e como formar formas com CSS. Não nos aprofundaremos em como as informações de um formulário são processadas e tratadas na parte traseira de um site. O processamento de formulários é um tópico mais profundo, fora do domínio deste livro. Por enquanto, ficaremos com a criação e o estilo de formulários.

## Iniciar um Formulário

Para adicionar um formulário a uma página, usaremos o elemento `<form>`. O elemento `<form>` identifica onde os elementos de controlo da página apareceram. Além disso, o elemento `<form>` envolverá todos os elementos incluídos no formulário, bem como um elemento `<div>`.

XXXIMAGEM

Um grupo de atributos diferentes podem ser aplicados ao elemento `<form>`, sendo o mais comum ação e método. O atributo de ação contém o URL para o qual as informações incluídas no formulário serão enviadas para processamento pelo servidor. O atributo do método é o método HTTP que os browsers devem usar para enviar os dados do formulário. Ambos os atributos `<form>` pertencem ao envio e ao processamento de dados.

## Campos de Texto e Textareas

Quando se trata de reunir a entrada de texto dos utilizadores, existem alguns elementos diferentes disponíveis para obter dados nos formulários. Especificamente, campos de texto e áreas de texto são usados para coletar dados baseados em texto ou string. Esses dados podem incluir passagens de conteúdo de texto, senhas, números de telefone e outras informações.

### Campos de texto

Um dos elementos principais usados para obter texto de utilizadores é o elemento `<input>`. O elemento `<input>` usa o atributo de tipo para definir qual tipo de informação deve ser capturada dentro do controlo. O valor de atributo de tipo mais popular é o texto, que denota uma única linha de entrada de texto.

Junto com a configuração de um atributo de tipo, é a melhor prática dar um elemento de `<input>` também um atributo de nome. O valor do atributo de nome é usado como o nome do controlo e é enviado juntamente com os dados de entrada para o servidor.

XXXIMAGEM

### Campos de texto Demo

O elemento `<input>` é autónomo, o que significa que ele usa apenas uma tag e não envolve qualquer outro conteúdo. O valor do elemento é fornecido pelos seus atributos e pelos seus valores correspondentes.

Originalmente, os dois únicos valores de atributo do tipo de texto eram texto e senha (para entradas de senha), no entanto, o HTML5 trouxe um grupo de novos valores de atributo de tipo.

Esses valores foram adicionados para fornecer um significado semântico mais claro para os insumos, além de proporcionar melhores controles aos utilizadores. Se um browser não entender um desses valores de atributo de tipo HTML5, ele retornará automaticamente ao valor do atributo de texto. Abaixo está uma lista dos novos tipos de entrada de HTML5.

*  color          
*  email          
*  range          
*  time           
*  date
*  month
*  search 
*  url
*  datetime
*  number
*  tel
*  week

Os seguintes elementos `<input>` mostram alguns desses valores de atributo de tipo HTML5 em uso, as figuras a seguir mostram como é que esses valores únicos podem aparecer dentro do iOS. Observe como os diferentes valores fornecem controlos diferentes, o que facilita a coleta de informações dos utilizadores.

XXXIMAGEM

XXXIMAGEM

XXXIMAGEM

XXXIMAGEM

XXXIMAGEM

XXXIMAGEM

XXXIMAGEM

### Textarea

Outro elemento que é usado para capturar dados baseados em texto é o elemento `<textarea>`. O elemento `<textarea>` difere do elemento `<input>` em que ele pode aceitar passagens maiores de texto que abrangem várias linhas. O elemento `<textarea>` também possui tags de início e fim que podem envolver texto sem formatação. Como o elemento `<textarea>` aceita apenas um tipo de valor, o atributo de tipo não se aplica aqui, mas o atributo name ainda é usado.

XXXIMAGEM

### Textarea Demo

XXXIMAGEM

O elemento `<textarea>` tem dois atributos de dimensão: cols para largura em termos da largura média de caracteres e linhas de altura em termos do número de linhas de texto visível. O tamanho de uma área de texto, no entanto, é mais comum ser identificado usando as propriedades de largura e altura dentro do CSS.

# Múltipla escolha de inputs & Menus

Além dos controlos de entrada baseados em texto, o HTML também permite que os utilizadores selecionem dados usando múltiplas opções e listas suspensas. Existem algumas opções e elementos diferentes para esses controlos de formulário, cada um dos quais tem benefícios distintos.

### Botões do rádio

Os botões de rádio são uma maneira fácil de permitir que os utilizadores façam uma escolha rápida de uma pequena lista de opções. Os botões de rádio permitem aos utilizadores selecionar apenas uma opção, ao contrário de várias opções.

Para criar um botão de opção, o elemento `<input>` é usado com um valor de atributo de tipo de rádio. Cada elemento de botão de rádio deve ter o mesmo valor de atributo de nome para que todos os botões dentro de um grupo correspondam uns aos outros.

Com entradas baseadas em texto, o valor de uma entrada é determinado pelo que um utilizador digita. Com botões de rádio, um utilizador faz uma seleção de múltipla escolha. Assim, temos que definir o valor de entrada, usando o atributo de valor, podemos definir um valor específico para cada elemento `<input>`.

Além disso, para pré-selecionar um botão de opção para utilizadores, podemos usar o atributo booleano verificado.

XXXIMAGEM

### Botões do rádio Demo

XXXIMAGEM

### Caixas de verificação

As caixas de verificação são muito semelhantes aos botões de rádio. Eles usam os mesmos atributos e padrões, com exceção da caixa de seleção como o seu valor de atributo de tipo. A diferença entre as duas é que as caixas de verificação permitem aos utilizadores selecionar vários valores e amarrá-los todos para um nome de controle, enquanto os botões de rádio limitam os usuários a um valor.

XXXIMAGEM

### Caixas de verificação Demo

XXXIMAGEM

### Listas suspensas

As listas suspensas são uma maneira perfeita de fornecer aos utilizadores uma longa lista de opções de forma prática. Uma longa coluna de botões de rádio ao lado de uma lista de opções diferentes não é apenas visualmente desagradável, é assustador e difícil para os utilizadores compreenderem, especialmente aqueles num dispositivo móvel. As listas suspensas, por outro lado, fornecem o formato perfeito para uma longa lista de opções.

Para criar uma lista suspensa, usaremos os elementos `<select>` e `<option>`. O elemento `<select>` envolve todas as opções do menu e cada opção de menu é marcada usando o elemento `<option>`.

O atributo name reside no elemento `<select>` e o atributo value reside nos elementos `<option>` que estão juntos no elemento `<select>`. O atributo value em cada elemento `<option>` corresponde ao atributo name no elemento `<select>`.

Cada elemento `<option>` envolve o texto (que é visível para os utilizadores) de uma opção individual dentro da lista.

Tal como o atributo booleano verificado para botões de opção e caixas de verificação, os menus suspensos podem usar o atributo booleano selecionado para pré-selecionar uma opção para utilizadores.

XXXIMAGEM

### Listas suspensas Demo

XXXIMAGEM 

### Seleções múltiplas

O múltiplo de atributos booleanos, quando adicionado ao elemento `<select>` para uma lista suspensa padrão, permite que um utilizador escolha mais de uma opção da lista de cada vez. Além disso, o uso do atributo booleano selecionado em mais de um elemento `<opção>` no menu irá pré-selecionar várias opções.

O tamanho do elemento `<select>` pode ser controlado usando CSS e deve ser ajustado adequadamente para permitir múltiplas seleções. Pode valer a pena informar aos utilizadores que para escolher várias opções, eles precisaram de manter pressionada a tecla Shift enquanto fazem o clique para fazer suas seleções.

XXXIMAGEM

### Seleções múltiplas Demo

XXXIMAGEM

## Formulário de Botões

Depois de um utilziador inserir as informações solicitadas, os botões permitem ao utilziador colocar essa informação em ação.

### Enviar entrada

Os utilizadores clicam no botão enviar para processar dados depois de preencher um formulário. O botão enviar é criado usando o elemento `<input>` com um valor de atributo de tipo de envio. O atributo de valor é usado para especificar o texto que aparece no botão.

XXXIMAGEM

### Enviar entrada Demo

XXXIMAGEM

### Botão de submeter

Como um elemento `<input>`, o botão enviar é autónomo e não pode envolver qualquer outro conteúdo. Se for desejado mais controlo sobre a estrutura e design da entrada, juntamente com a capacidade de juntar outros elementos, o elemento `<button>` pode ser usado.

O elemento `<button>` executa da mesma maneira que o elemento `<input>` com o valor de atributo de tipo de submit, no entanto, inclui etiquetas de abertura e fecho, que podem conter outros elementos. Por padrão, o elemento `<button>` atua como se tivesse um valor de atributo de tipo de envio, portanto, o atributo e o valor do tipo podem ser omitidos no elemento `<button>` se desejar.

Em vez de usar o atributo value para controlar o texto dentro do botão submit, o texto que aparece entre as tags de abertura e de fecho do elemento `<button>` aparecerá.

XXXIMAGEM

### Botão de submeter Demo

XXXIMAGEM

## Outras Entradas

Além dos aplicativos que acabamos de discutir, o elemento `<input>` possui alguns outros casos de uso. Estes incluem a passagem de dados ocultos e a anexação de arquivos durante o processamento do formulário.

### Entrada oculta

As entradas ocultas fornecem uma maneira de passar dados para o servidor sem exibi-lo aos utilizadores. As entradas ocultas normalmente são usadas para rastrear códigos, chaves ou outras informações que não são pertinentes para o utilizadores, mas são úteis ao processar o formulário. Esta informação não é exibida na página, no entanto, ele pode ser encontrado visualizando o código-fonte de uma página. Portanto, não deve ser usado para informações sensíveis ou seguras.

Para criar uma entrada oculta, você usa o valor oculto para o atributo de tipo. Além disso, inclua os valores de atributo de nome e valor apropriados.

XXXIMAGEM

### Entrada de arquivos

Para permitir que os utilizadores adicionem um arquivo a um formulário, como anexar um arquivo a um e-mail, use o valor do arquivo para o atributo de tipo.

XXXIMAGEM

### Entrada de arquivos Demo

XXXIMAGEM

Infelizmente, o estilo de um elemento `<input>` que tem um valor de atributo de tipo de arquivo é uma tarefa difícil com o CSS. Cada browser possui o seu próprio estilo de entrada padrão e nenhum fornece muito controlo para substituir o estilo padrão. O JavaScript e outras soluções podem ser empregadas para permitir a entrada de arquivos, mas são um pouco mais difíceis de construir.

## Organizar elementos do formulário

Saber como capturar dados com entradas é metade da batalha. Organizar elementos de formulário e controlos de maneira utilizável é a outra metade. Ao interagir com formulários, os utilizadores precisam de entender o que está a ser solicitado e como fornecer a informação solicitada.

Ao usar rótulos, setas e legendas, podemos organizar melhor os formulários e orientar os utilizadores para adequá-los adequadamente.

### Rótulo

Os rótulos fornecem legendas ou títulos para controlos de formulário, vinculando-os inequivocamente e criando uma forma acessível para todos os utilizadores e tecnologias assistivas. Criado usando o elemento `<label>`, os rótulos devem incluir texto que descreva as entradas ou controls que eles pertencem.

As etiquetas podem incluir um atributo for. O valor do atributo for deve ser o mesmo que o valor do atributo id no controle de formulário ao qual o rótulo corresponde. A correspondência dos valores de atributo for e id atribui os dois elementos, permitindo aos utilizadores clicar no elemento `<label>` para trazer foco para o controlo de formulário apropriado.






