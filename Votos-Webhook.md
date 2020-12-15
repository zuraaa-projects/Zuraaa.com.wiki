Com o Webhook dos votos você pode ver quando alguem vota no seu bot
> O url que você vai colocar não é o do Webhook do discord

O servidor enviara um `POST` para o url especificado com os seguintes dados:
|                    |Type:      |Descrição:                                                 |
|--------------------|:---------:|:---------------------------------------------------------:|
| user               | Object    |Os dados do usuário que votou                              |
| user._id           | String    |O id do usuário que votou                                  |
| user.username      | String    |O nome do usuário que votou                                |
| user.disciminator  | String    |O disciminador do usuário que votou                        |
| user.avatar        | String    |O hash do avatar do usuário  que votou                     |
| total_votes        | Integer   |O total de votos que o bot tem                             |

Ele também vai enviar o header `Authorization` com conteúdo que você especificou é altamente recomendável que você faça uma verificação usando ele

## Exemplo em JS 
para esse exmplo vamos usar o `express` e o `body-parser` que podem ser instalados com o comando: `npm i express body-parser --save`
Você tambem precisa de ter a porta especificada aberta no seu roteador (a desse exemplo é a `3000`) 

```JS
const express = require('express');
const bodyParser = require('body-parser');
const app = express();
app.use(bodyParser.json());

app.post('/votos', (req, res) => {
  if(req.headers.authorization == "< o header que você colocou no site>") {
      console.log(`O usuario: ${req.body.user.username}#${req.body.user.discriminator} [${req.body.user._id}] votou no bot`);
  }
});

app.listen(3000, () => console.log('Servidor Express Ligado na porta 3000'));
```