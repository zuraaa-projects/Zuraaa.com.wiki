No campo `Webhook` do formulário, você tem 2 opções.

## Discord/Guilded
A opção Discord/Guilded, significa que é um Webhook formatado para usar no Discord ou no Guilded, que também tem suporte.
O URL é fornecido pelo Discord ou pelo Guilded na parte de `Webhooks`, você só deve copiar o URL e colar no devido campo.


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