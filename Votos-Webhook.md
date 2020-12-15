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