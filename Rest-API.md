Na API Rest você poderá obter os dados públicos do Zuraaa! 

### Url base da API:
* https://zuraaa.com/api

### EndPoints:

#### Pegar dados de um usuário 
* `GET` https://zuraaa.com/api/users/{id} 

##### Entradas:
* URL:

|          |Descrição:           |Exemplo:          |
|----------|:-------------------:|:----------------:|
| id       |ID do usuário Discord|274289097689006080|

##### Saída:
* Código: `404` (Saída ocorre quando o usuário da id informada não existe ou não se cadastrou)
```
Not Found
``` 

* Código: `200` (Usuário encontrado e dados fornecidos)

|                    |Type:      |Descrição:                                                 |
|--------------------|:---------:|:---------------------------------------------------------:|
| dates              | Object    |Datas relacionadas a conta                                 |
| dates.firstSeen    | String    |Data da criação da conta                                   |
| dates.lastBotAdd   | String    |Data do ultimo bot que o usuário adicionou                 |
| dates.nextVote     | String    |Data da expiração do cooldown do voto do usuário           |
| details            | Object    |Algumas informações extras do usuário                      |
| details.description| String?   |Biografia do usuário (WIP)                                 |
| _id                | String    |Id do usuário (O mesmo da url)                             |
| username           | String    |Nome de usuário do Discord                                 |
| avatar             | String    |Hash do avatar do discord que esta sendo exibido no Zuraaa!|
