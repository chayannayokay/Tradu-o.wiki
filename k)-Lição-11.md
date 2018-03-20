# Organizar dados em tabelas

As tabelas HTML foram criadas para fornecer uma maneira direta de marcar dados tabulares estruturados e exibir esses dados num formulário que seja fácil de ler e digerir.

Quando o HTML estava a ser desenvolvido, no entanto, o CSS não era amplamente suportado nos navegadores, então as tabelas eram o principal meio pelo qual os sites foram criados. Eles foram usados ​​para posicionar conteúdo, bem como para construir o layout geral de uma página. Isso funcionou na época, mas não foi para o qual a tabela de marcação foi destinada, e isso levou a muitos outros problemas associados.

Felizmente, percorremos um longo caminho desde então. Hoje as tabelas são usadas especificamente para organizar dados (como deveriam ser), e o CSS é livre para continuar com os trabalhos de posicionamento e layout.

Construir tabelas de dados ainda tem os seus desafios. Como uma tabela deve ser construída em HTML depende em grande parte dos dados e como ele deve ser exibido. Então, uma vez que eles são marcados em HTML, as tabelas precisam de ser denominadas com CSS para tornar a informação mais legível e compreensível para os usuários.

# Criando uma tabela

As tabelas são compostas por dados contidos em colunas e linhas e o HTML fornece vários elementos diferentes para definir e estruturar esses itens. No mínimo, uma tabela deve consistir em elementos `<table>`, `<tr>` (linha da tabela) e `<td>` (dados da tabela). Para maior estrutura e valor semântico adicional, as tabelas podem incluir o elemento `<th>` (cabeçalho da tabela) e alguns outros elementos também. Quando todos esses elementos trabalham juntos, eles produzem uma tabela sólida.

## Tabela

Usamos o elemento `<table>` para inicializar uma tabela numa página. Usar o elemento `<table>` significa que as informações dentro deste elemento serão dados tabulares exibidos nas colunas e linhas necessárias.

`<table>`

  `...`

`</table>`

## Linha da tabela

Uma vez que uma tabela foi definida em HTML, as linhas da tabela podem ser adicionadas usando o elemento `<tr>`. Uma tabela pode ter várias linhas de tabela ou elementos `<tr>`. Dependendo da quantidade de informações que há para exibir, o número de linhas da tabela pode ser substancial.

`<table>`

  `<tr>`

    `...`

  `</tr>`

  `<tr>`

    `...`

  `</tr>`

`</table>`

## Dados da tabela

Uma vez que uma tabela é definida e as linhas dentro dessa tabela foram configuradas, as células de dados podem ser adicionadas à tabela através dos dados da tabela, ou `<td>`, elemento. Listando vários elementos `<td>` um após o outro criará colunas dentro de uma linha de tabela.

`<table>`

  `<tr>`

    `<td>Don&#8217;t Make Me Think by Steve Krug</td>`

    `<td>In Stock</td>`

    `<td>1</td>`

    `<td>0.02</td>`

  `</tr>`

  `<tr>`

    `<td>A Project Guide to UX Design by Russ Unger &#38; Carolyn Chandler</td>`

    `<td>In Stock</td>`

    `<td>2</td>`

    `<td>2.94 (6.47 &#215; 2)</td>`

  `</tr>`

  `<tr>`

    `<td>Introducing HTML5 by Bruce Lawson &#38; Remy Sharp</td>`

    `<td>Out of Stock</td>`

    `<td>1</td>`

    `<td>2.23</td>`

  `</tr>`

  `<tr>`

    `<td>Bulletproof Web Design by Dan Cederholm</td>`

    `<td>In Stock</td>`

    `<td>1</td>`

    `<td>0.17</td>`

  `</tr>`

`</table>`

## Demonstração de uma Tabela

### HTML

`<table>`

  `<tr>`

    `<td>Don&#8217;t Make Me Think by Steve Krug</td>`

    `<td>In Stock</td>`

    `<td>1</td>`

    `<td>0.02</td>`

  `</tr>`

  `<tr>`

    `<td>A Project Guide to UX Design by Russ Unger &#38; Carolyn Chandler</td>`

    `<td>In Stock</td>`

    `<td>2</td>`

    `<td>2.94 (6.47 &#215; 2)</td>`

  `</tr>`

  `<tr>`

    `<td>Introducing HTML5 by Bruce Lawson &#38; Remy Sharp</td>`

    `<td>Out of Stock</td>`

    `<td>1</td>`

    `<td>2.23</td>`

  `</tr>`

  `<tr>`

    `<td>Bulletproof Web Design by Dan Cederholm</td>`

    `<td>In Stock</td>`

    `<td>1</td>`

    `<td>0.17</td>`

  `</tr>`

`</table>`

## Cabeçalho da tabela

Para designar um título para uma coluna ou linha de células, o elemento de cabeçalho da tabela, `<th>`, deve ser usado. O elemento `<th>` funciona como o elemento `<td>` na medida em que cria uma célula para dados. O valor para usar o elemento `<th>` sobre o elemento `<td>` é que o elemento do cabeçalho da tabela fornece o valor semântico ao significar que os dados dentro da célula são um título, enquanto o elemento `<td>` representa apenas um dado genérico.

A diferença entre os dois elementos é semelhante à diferença entre cabeçalhos (elementos `<h1>` a `<h6>`) e parágrafos (`<p>` elementos). Embora o conteúdo de um título possa ser colocado dentro de um parágrafo, não faz sentido fazê-lo. Especificamente, usar um título adiciona mais valor semântico ao conteúdo. O mesmo é verdadeiro para cabeçalhos de tabela.

Os cabeçalhos de tabela podem ser usados ​​tanto em colunas quanto em linhas; os dados dentro de uma tabela determinam onde os cabeçalhos são apropriados. O atributo do _scope_ ajuda a identificar exatamente o conteúdo a que um cabeçalho da tabela se relaciona. O atributo de escopo indica com os valores **col**, **row**, **colgroup** e **rowgroup** se um cabeçalho de tabela se aplica a uma linha ou coluna. Os valores mais utilizados são **col** e **row**. O valor **col** indica que cada célula dentro da coluna se relaciona diretamente com esse cabeçalho da tabela e o valor da linha indica que cada célula dentro da linha se relaciona diretamente com esse cabeçalho da tabela.

Usando o elemento `<th>`, juntamente com o atributo de _scope_, ajuda enormemente os leitores de tela e as tecnologias de apoio a entender uma tabela. Portanto, eles também são benéficos para aqueles que navegam numa página da web usando essas tecnologias.

Além disso, dependendo do navegador, cabeçalhos de tabela podem receber algum estilo padrão, geralmente negrito e centrado.

`<table>`

  `<tr>`

    `<th scope="col">Item</th>`

    `<th scope="col">Availability</th>`

    `<th scope="col">Qty</th>`

    `<th scope="col">Price</th>`

  `</tr>`

  `<tr>`

    `<td>Don&#8217;t Make Me Think by Steve Krug</td>`

    `<td>In Stock</td>`

    `<td>1</td>`

    `<td>0.02</td>`

  `</tr>`

  `<tr>`

    `<td>A Project Guide to UX Design by Russ Unger &#38; Carolyn Chandler</td>`

    `<td>In Stock</td>`

    `<td>2</td>`

    `<td>2.94 (6.47 &#215; 2)</td>`

  `</tr>`

  `<tr>`

    `<td>Introducing HTML5 by Bruce Lawson &#38; Remy Sharp</td>`

    `<td>Out of Stock</td>`

    `<td>1</td>`

    `<td>2.23</td>`

  `</tr>`

  `<tr>`

    `<td>Bulletproof Web Design by Dan Cederholm</td>`

    `<td>In Stock</td>`

    `<td>1</td>`

    `<td>0.17</td>`

  `</tr>`

`</table>`




