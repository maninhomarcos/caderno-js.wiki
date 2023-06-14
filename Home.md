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

´ 
     <body>
     <button type="button" id="time">texto do botão</button> 
     <p id="demo">Texto do paragrafo</p>
     </body>

`
4. Adicionar função onclick(Ao clicar) ao botão para assim que o usuário clique no botão exibir a data Exemplo:


      <body>
      <button type="button"onclick="document.getElementById('demo').innerHTML = Date()">texto do botão</button>
      <p id="demo">Texto do paragrafo</p> 
      </body>