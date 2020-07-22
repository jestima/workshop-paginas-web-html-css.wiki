# Workshop básico de HTML e CSS @ IADE-Universidade Europeia
## 1. Introdução
### 1.1. O que é e para que serve HTML
**HTML** significa **Hyper Text Markup Language**, que é a linguagem mais usada no desenvolvimento de páginas Web. Foi criada por Berners-Lee no final de 1991 mas apenas em 1995 é que foi considerada uma linguagem standard, através da especificação "HTML 2.0". Atualmente estamos na versão HTML5 que foi publicada em 2012.

HTML é uma linguagem de marcação, que é usada para "marcar" um documento de texto com etiquetas que dizem ao navegador "browser" de que forma o conteúdo deve ser estruturado quando é mostrado.

Serve para definir a estrutura de páginas Web através da utilização de etiquetas disponíveis na linguagem HTML.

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

### 1.3. Etiquetas (tags) e elementos em HTML

As etiquetas (_Tags_) utilizadas para "marcar" conteúdo e têm a forma **\<nome da etiqueta>**. Na sua maioria, as etiquetas marcam o conteúdo no início na forma **\<etiqueta>**, e no fim na forma **\</etiqueta>**.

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

Ao conjunto das etiquetas com o respetivo conteúdo chamamos elementos HTML. Por exemplo, **\<h1>Isto é um texto que é mostrado como cabeçalho\</h1>** é um **elemento h1**.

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
## 4. Formatação HTML
## 5. Etiquetas Meta (Meta tags) em HTML
## 6. Comentários em HTML
## 7. Imagens em HTML
## 8. Tabelas em HTML
## 9. Listas em HTML
## 10. Links em HTML
## 11. Layout com tabelas em HTML




