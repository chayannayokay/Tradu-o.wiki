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

*  color          *  date           *  datetime
*  email          *  month          *  number
*  range          *  search         *  tel
*  time           *  url            *  week






























































