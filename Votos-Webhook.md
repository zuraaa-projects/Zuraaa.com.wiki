No campo `WebHook` do formulário, você tem 2 opções.

## Discord
A opção Discord, significa que é um WebHook formatado para usar no Discord.
Você pega o URL de um WebHook do Discord e coloca lá, então irá receber a mensagem no canal do WebHook ao votar.

## Servidor próprio
Nessa opção você coloca o link para o seu servidor, que será chamado.
Usando essa opção, é ativada a opção `Authorization Header´, isso é um Header que pode ser usado para verificar se foi mesmo o Zuraaa que chamou o WebHook.
Você receberá o seguinte JSON:
```json
{
  "type": "vote",
  "data": {
    "user_id": "ID do usuário que votou",
    "bot_id": "ID do bot que foi votado",
    "votes": 112
  }
}
```
Sendo o `votes` o número atual de votos do bot.