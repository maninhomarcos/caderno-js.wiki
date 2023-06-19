# Tutorial - como exibir data em documento html.
1. Criar um arquivo index.html
2. Colocar tags iniciais (html:5)

exemplo:

     <!DOCTYPE html>

     <html lang="en">
     <head>
     <meta charset="UTF-8">
     <meta http-equiv="X-UA-Compatible" content="IE=edge">
     <meta name="viewport" content="width=device-width, initial-scale=1.0">
     <title>Document</title>
     </head>
     <body>
     </body>
     </html> 


3. Criar um botão no html e uma paragrafo com Id especificado exemplo: 

    
     `<button type="button" id="time">texto do botão</button> `<br>
     `<p id="demo">Texto do paragrafo</p>`
   


4. Adicionar função onclick(Ao clicar) ao botão para assim que o usuário clique no botão exibir a data Exemplo:


      
      `<button type="button"onclick="document.getElementById('demo').innerHTML = Date()">texto do botão</button>`<br>
      `<p id="demo">Texto do paragrafo</p>` 
      



# botão com html e js

criar um arquivo index.html

adicionar as tgs iniciais do html ou escrever html:5 se preferir

exemplo: 


     <!DOCTYPE html>
     <html lang="en">
     <head>
     <meta charset="UTF-8">
     <meta http-equiv="X-UA-Compatible" content="IE=edge">
     <meta name="viewport" content="width=device-width, initial-scale=1.0">
     <title>Document</title>
     </head>
     <body>
     </body>
     </html> 


3.Criar um botão no html e uma paragrafo com Id especificado exemplo: <body>

<button type="button" id="time">texto do botão</button> 

<p id="demo">Texto do paragrafo</p>

</body>

Criar um arquivo script.js e likar o arquivo no código html exemplo:
<body>

<script src="java.js"></script>

</body>

5.criar uma função javascript exemplo:

function time() {

}

Nesse exemplo criamos uma função vazia a qual deve ter seu conteúdo especificado entre as chaves no código

6.criar uma função que exiba a data ao clicar no botão exemplo:

function time() {

document.getElementById("new").innerHTML = Date();

}

Essa função tem o mesmo efeito da anterior mudando o fato de o código ser menor e ele estar presente em um arquivo separado.

7.agora falta apenas linkara função com o botão no codigo html exemplo:

clique para exibir data atual

link para a pg: https://maninhomarcos.github.io/caderno-js/