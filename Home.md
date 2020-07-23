# Workshop básico de construção de páginas Web com HTML e CSS @ IADE-Universidade Europeia
23/07/2020

## 1. Introdução

* Bem-Vindos ao **Workshop básico de construção de páginas Web com HTML e CSS** do **IADE-Universidade Europeia**.
* Este Workshop está dividido em 2 partes:
   * Uma primeira parte onde vamos falar sobre conceitos e ver alguns exemplos;
   * Uma segunda parte onde vocês vão desenvolver um projeto que consiste numa página Web sobre vocês próprios.
* Pelo meio faremos um pequeno intervalo

* vamos ver se alguém já conhece ou desenvolveu em HTML e CSS

### 1.1. O que é e para que serve HTML e CSS

**HTML** significa **Hyper Text Markup Language**, que é a linguagem mais usada no desenvolvimento de páginas Web. Foi criada por Berners-Lee no final de 1991 mas apenas em 1995 é que foi considerada uma linguagem standard, através da especificação "HTML 2.0". Atualmente estamos na versão HTML5 que foi publicada em 2012.

HTML é uma linguagem de marcação, que é usada para "marcar" um documento de texto com etiquetas que dizem ao navegador "browser" de que forma o conteúdo deve ser estruturado quando é mostrado.

Serve para definir a estrutura de páginas Web através da utilização de etiquetas disponíveis na linguagem HTML.

**CSS** significa **Cascading Style Sheets** e serve para descrever como é que os elementos HTML vão ser mostrados no ecrã quando alguém aceder à página Web.

### 1.2. Documento HTML básico (Hello World) e a sua estrutura

```
<!DOCTYPE html>
<html>

   <head>
      <title>Este é o título do documento</title>
   </head>
	
   <body>
      <h1>Isto é um cabeçalho</h1>
      <p>Isto representa o conteúdo do documento ... </p>
   </body>
	
</html>
```
Para conseguirmos criar uma página com este código HTML, podemos usar um editor de texto e guardar a página com a extensão **html**.

### 1.3. Etiquetas (tags) e elementos em HTML

As **etiquetas** (_Tags_) são utilizadas para "marcar" conteúdo e têm a forma de **\<nome da etiqueta>**. Na sua maioria, as etiquetas marcam o conteúdo no início no formato **\<etiqueta>**, e no fim no formato **\</etiqueta>**.

Para aprender-mos HTML teremos que estudar as etiquetas que existem de forma a conseguirmos estruturar documentos HTML. Aqui esão algumas etiquetas básicas de HTML e veremos outras um pouco mais à frente.

| **Etiqueta**       | **Descrição**                                                               |
|--------------------|-----------------------------------------------------------------------------|
| **\<!DOCTYPE...>** | Define a versão do HTML e o tipo de documento                               |
| **\<html>**        | Define o documento completo HTML                                            |
| **\<head>**        | Representa a informação do cabeçalho do documento HTML                      |
| **\<title>**       | Representa o título do documento e é colocada dentro da secção <head>       |
| **\<body>**        | Representa o corpo do documento, que inclui o conteúdo que vai ser mostrado |
| **\<h1>**          | Representa um cabeçalho de nível 1                                          |
| **\<p>**           | Representa um parágrafo                                                     |

#### Elementos HTML

Ao conjunto das etiquetas com o respetivo conteúdo chamamos **elementos HTML**. Por exemplo, **\<h1>Isto é um texto que é mostrado como cabeçalho\</h1>** é um **elemento h1**.

Os elementos HTML podem estar contidos uns dentro dos outros. Podemos observar esse comportamento no exemplo anterior.

### 1.4. Declaração <!DOCTYPE>

A declaração \<!DOCTYPE> que normalmente surge no início de uma página HTML serve para o navegador (_browser_) saber qual a versão HTML utilizada no documento. Para a versão atual HTML5 a declaração deve ser **\<!DOCTYPE html>**.

## 2. Etiquetas HTML básicas

Vamos agora estudar algumas etiquetas importantes.

### 2.1. Etiqueta de cabeçalhos (headings)

Os cabeçalhos são usados para formatar texto que queremos destacar. O destaque pode ser realizado através de vários níveis hierarquicos, através das etiquetas **\<h1>**, **\<h2>**, **\<h3>**, **\<h4>**, **\<h5>**, e **\<h6>**.

Vamos testar no browser:

```
<!DOCTYPE html>
<html>

   <head>
      <title>Exemplos de cabeçalhos</title>
   </head>
	
   <body>
      <h1>Cabeçalho 1</h1>
      <h2>Cabeçalho 2</h2>
      <h3>Cabeçalho 3</h3>
      <h4>Cabeçalho 4</h4>
      <h5>Cabeçalho 5</h5>
      <h6>Cabeçalho 6</h6>
   </body>
	
</html>
```

### 2.2. Etiqueta de Parágrafo

Esta etiqueta é usada para estruturar o texto em diferentes parágrafos. O texto de cada parágrafo deverá ser colocado entre a etiqueta de abertura de parágrafo **\<p>** e a etiqueta de fecho de parágrafo **\</p>**.

```
<!DOCTYPE html>
<html>

   <head>
      <title>Exemplo de parágrafos</title>
   </head>
	
   <body>
      <p>Primeiro parágrafo de texto.</p>
      <p>Segundo parágrafo de texto.</p>
      <p>Terceiro parágrafo de texto.</p>
   </body>
	
</html>
```

### 2.3. Etiqueta de quebra de linha

Se pretendermos forçar uma parte do texto de um parágrafo a começar na linha seguinte, sem criar um novo parágrafo, então temos que usar uma etiqueta que define uma quebra de linha **\<br />**. Este é um elemento vazio, ou seja, não há etiqueta de início e de fim, mas apenas uma única etiqueta.

Vamos testar:

```
<!DOCTYPE html>
<html>

   <head>
      <title>Exemplo de etiqueta de quebra de linha</title>
   </head>
	
   <body>
      <p>Muito Obrigado<br />
         IADE<br />
         Av. Dom Carlos | 4<br />
         1200-649 Lisboa, Portugal</p>
   </body>
	
</html>
```

### 2.4. Etiqueta para centrar conteúdo

Podemos usar a etiqueta **\<center>** para centrar o texto em relação à página ou à célula de uma tabela. Há outra formas de fazer isto, que veremos mais à frente.

Vamos testar:

```
<!DOCTYPE html>
<html>

   <head>
      <title>Exemplo para centrar texto</title>
   </head>
	
   <body>
      <p>Este texto não está centrado</p>
      
      <center>
         <p>Este texto está centrado.</p>
      </center>
   </body>
	
</html>
```

### 2.5. Etiqueta para criar linhas horizontais

As linhas horizontais podem ser interessantes para separar visualmente seções de um documento. a tag **\<tr>** pode ser utilizada para esse efeito.

Vamos testar:

```
<!DOCTYPE html>
<html>

   <head>
      <title>Exemplo de linhas horizontais</title>
   </head>
	
   <body>
      <p>Este parágrafo está acima da linha</p>
      <hr />
      <p>Este parágrafo está abaixo da linha horizontal</p>
   </body>
	
</html>
```

## 3. Atributos HTML

Até agora temos usados etiquetas HTML no seu formato mais simples. Por exemplo, o elemento parágrafo no formato \<p>. No entanto, a maioria das etiquetas pode conter também atributos, que são constituídos por pares de **nome** e **valor**:
* O **Nome** representa a propriedade que pretendemos definir;
* O **Valor** representa o valor que pretendemos atribuir à propriedade.

Por exemplo, se pretendermos alinhar um parágrafo à direita, podemos definir essa propriedade na etiqueta \<p>, seguindo o formato ```<p align = "right"> Texto alinhado à direita</p>```

Vamos testar:

```
<!DOCTYPE html> 
<html>
 
   <head> 
      <title>Exemplo de utilização de um atributo de alinhamento</title> 
   </head>
	
   <body> 
      <p align = "left">Este texto está alinhado à esquerda</p> 
      <p align = "center">Este texto está alinhado ao centro</p> 
      <p align = "right">Este texto está alinhado à direita</p> 
   </body>
	
</html>
```

Aqui está uma lista exaustiva de atributos para as etiquetas HTML: [https://www.w3schools.com/tags/ref_attributes.asp](https://www.w3schools.com/tags/ref_attributes.asp)

## 4. O atributo HTML **style**

O atributo HTML ```style``` serve para adicionar estilos de formatação a elementos HTML, tais como a cor, a fonte, o tamanho, entre outros.
O atributo ```style``` tem a seguinte sintax: ```<etiqueta style="propriedade:valor;">```. A **propriedade** é na verdade uma propriedade CSS, de que falaremos um pouco mais à frente.

Vamos testar alguns exemplos:

```
<!DOCTYPE html>
<html>

   <head> 
      <title>Exemplo de utilização da propriedade style</title> 
   </head>

   <body>

      <p>Este texto é normal</p>
      <p style="color:red;">Este texto é vermelho</p>
      <p style="color:blue;">Este texto é azul</p>
      <p style="font-size:60px;">Este texto é grande</p>

   </body>
</html>
```

## 5. Elementos de Formatação HTML

Aqui estão alguns elementos de formatação HTML:

* ```<b>``` - negrito
* ```<i>``` - itálico
* ```<u>``` - sublinhado
* ```<sup>``` - superior à linha
* ```<sub>``` - inferior à linha

vamos testar:

```
<!DOCTYPE html>
<html>

   <head>
      <title>Exemplos de formatação de texto com elementos HTML</title>
   </head>
	
   <body>
      <p>A palavra seguinte está em <b>negrito</b>.</p>
      <p>A palavra seguinte está em <i>itálico</i>.</p>
      <p>A palavra seguinte está <u>sublinhada</u>.</p>
      <p>A palavra seguinte está <sup>superior</sup> à linha.</p>
      <p>A palavra seguinte está <sub>inferior</sub> à linha.</p>
   </body>
	
</html>
```

## 6. Comentários em HTML

Muitas vezes é necessário adicionar comentários ao código HTML que não pretendemos que sejam mostrados com a página Web. Os comentários podem ser adicionados no formato ```<!-- escrever os comentários aqui dentro -->```.

Vamos testar com um dos exemplos anteriores.

## 7. Cores em HTML

As cores em HTML podem ser especificadas de várias formas. Uma delas é através do seu nome. A linguagem HTML suporta [140 nomes de cores standard](https://www.w3schools.com/colors/colors_names.asp).

Exemplos de cor de fundo (_background color_):

```
<h1 style="background-color:Tomato;">Bem-vindos</h1>
<p style="background-color:DodgerBlue;">Este é um workshop sobre construção de páginas Web, que está a ser ministrado no IADE-Universidade Europeia. Estamos a aprender a construir páginas Web simples utilizando a linguagem HTML e um pouco de CSS.</p>
```

Exemplos de cor do texto:

```
<h1 style="color:Tomato;">Bem-vindos</h1>
<p style="color:DodgerBlue;">Este é um workshop sobre construção de páginas Web, que está a ser ministrado no IADE-Universidade Europeia. Estamos a aprender a construir páginas Web simples utilizando a linguagem HTML e um pouco de CSS.</p>
```

Exemplos de cor dos limites (_border color_):

```
<h1 style="border:2px solid Tomato;">Bem-vindos</h1>
<h1 style="border:4px solid Violet;">Bem-vindos</h1>
```

## 8. HTML Links - Hyperlinks

HTML links permitem-nos criar ligações que nos redirecionam para outras páginas. Normalmente, quando passamos o rato sobre um link, o seu icon altera-se para uma mão. O elemento que nos permite definir links é a etiqueta ```<a>```, com a sintax ```<a href="url">texto a mostrar</a>```

Por exemplo:

```
<a href="https://www.iade.europeia.pt/cursos/licenciaturas/licenciaturas/engenharia-de-informatica">Visita a página da Licenciatura em Engenharia Informática do IADE</a>
```

## 9. Imagens em HTML

As imagens usam um elemento HTML específico, designado ```<img>```, que, juntamente com determinados atributos, permite mostrar imagens numa página Web. Há dois atributos que são obrigatórios:
* ```src``` - representa o caminho para a imagem;
* ```alt``` - especifica o texto alternativo que é utilizado se a imagem não puder ser visualizada.

Opcionalmente, é possível alterar o tamanho da imagem que vai ser mostrada na página Web. Para isso usam-se os atributos ```Width``` e ```Height```. 

Vamos testar:
```
<img src="ue-iade-h75[1].png" alt="IADE logo" width="128" height="128">

<img src="ue-iade-h75[1].png" alt="IADE logo" style="width:128px;height:128px;">
```

#### imagens como links

As imagens podem ser usadas como links para ligarem a outras páginas. Para isso é necessário defenir a imagem dentro do elemento ```<a> ... </a>```.

Por exemplo:

```
<a href="https://www.iade.europeia.pt/">
   <img src="ue-iade-h75[1].png" alt="IADE logo">
</a>
```

## 10. Tabelas em HTML

Tabelas são uma forma de organizar conteúdo em linhas e colunas. São também uma forma de definirmos o layout de uma página Web, como iremos ver mais à frente.

#### Definir uma tabela

A forma de definir uma tabela é através do elemento ```<table>```. Cada linha da tabela é definida através do elemento ```<tr>```, e cada célula através do elemento ```<td>```. Existe ainda o elemento ```<th>``` que permite definir os cabeçalhos da tabela (tipicamente a primeira linha).

Vamos ver um exemplo:

```
<table style="width:100%">
   <tr>
      <th>Nome</th>
      <th>Sobrenome</th>
      <th>Idade</th>
   </tr>
   <tr>
      <td>António</td>
      <td>altivo</td>
      <td>20</td>
   </tr>
   <tr>
      <td>Maria</td>
      <td>Pereira</td>
      <td>19</td>
   </tr>
</table>
```

## 11. Listas em HTML

Permitem agrupar um conjunto de items relacionados em listas, que podem ser ordenadas (```<ol>```) ou não ordenadas (```<ul>```). Cada item da lista é definido através do elemento ```<li>```.

Vejamos agora um exemplo de uma lista não ordenada:

```
<ul>
   <li>Engenharia Informática</li>
   <li>Informática de Gestão</li>
   <li>Desenvolvimento de Jogos</li>
   <li>Tecnologias Criativas</li>
</ul>
```

Vejamos agora um exemplo de uma lista ordenada:

```
<ol>
   <li>Engenharia Informática</li>
   <li>Informática de Gestão</li>
   <li>Desenvolvimento de Jogos</li>
   <li>Tecnologias Criativas</li>
</ol>
```

## 12. Layout com tabelas em HTML

A forma mais popular de definir o layout de uma página é através da utilização de tabelas.

Vejamos o exemplo seguinte:

```
<!DOCTYPE html>
<html>

   <head>
      <title>Layout HTML utilizando tabelas</title>
   </head>

   <body>
      <table width = "100%" border = "0">
         
         <tr>
            <td colspan = "2" style="background-color:Tomato;">
               <h1>Página Web sobre o IADE-Universidade Europeia</h1>
            </td>
         </tr>
         <tr valign = "top">
            <td style="background-color:Gray; width:50;">
               <b>Lista de cursos</b><br />
               Engenharia Informática<br />
               Informática de Gestão<br />
               Desenvolvimento de Jogos<br />
               Tecnologias Criativas...
            </td>
            
            <td style="background-color:LightGray; width:100; height:200;">
               Texto sobre o IADE e a Universidade Europeia
            </td>
         </tr>
         <tr>
            <td colspan = "2" style="background-color:Orange;">
               <center>
                  Copyright IADE-UE 2020
               </center>
            </td>
         </tr>
         
      </table>
   </body>

</html>
```

## Referências
[1] Este tutorial foi baseado no tutorial da W3Scools disponível [aqui](https://www.w3schools.com/html/default.asp)
