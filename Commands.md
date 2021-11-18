# Commands
Here you will find information about all commands currently available on CEOGAME Manager and how to use each one.

Summary:
- [valor](#valor)
- [pagar](#pagar)
- [marketing](#marketing)
- [nempresas](#nempresas)
- [rodada](#rodada)
- [emails](#emails)
- [turnos](#turnos)

### valor
Usage: `valor`

Description: Returns the total value of all your companies, their balance, your patrimony and personal balance.

Return example:
```
Valor total do seu patrimônio: R$6,588,035,849.00
```

### pagar
Usage: `valor`

Description: Pays all the bills for the desired round.

Input: `Rodada:` will ask for the round you wish to pay the bills for.

Example input: `Rodada: 171`

Return example:
```
Conta paga para empresa 8373
Saldo: 493797060
Turnos: 49
Conta paga para empresa 8359
Saldo: 518878010
Turnos: 48
Conta paga para empresa 8344
Saldo: 446214150
Turnos: 47
Conta paga para empresa 8371
Saldo: 523402410
Turnos: 46

Todas as solicitações foram enviadas.
```

### marketing
Usage: `marketing`

Description: Signs another contract with all marketing companies available. WARNING: It will pay for another contract even if you have a contract still running, which will, in return, stack contracts and may make you run out of rounds/money.

Return example:
200 SUCCESS:
```
<bound method Response.json of <Response [200]>>
<bound method Response.json of <Response [200]>>
<bound method Response.json of <Response [200]>>
```

401 UNAUTHORIZED:
```
<bound method Response.json of <Response [401]>>
<bound method Response.json of <Response [401]>>
<bound method Response.json of <Response [401]>>
```

**NOTE:** These messages will be changed in the near future, currently the HTTP Response status code is provided, 200 being OK (meaning success) and 400 being BAD REQUEST (meaning there's something wrong with the action you're trying to do) and 401 UNAUTHORIZED (meaning your authorization token is invalid or expired)

### nempresas
Usage: `nempresas`

Aliases:
- `number`

Description: Returns the number of companies you currently have open.

Return example:
```
Você tem 65 empresas.
```
```
Você tem 1 empresa.
```

### rodada
Usage: `rodada`

Description: Returns the number of the current round the game is at.

Return example:
```
O jogo está na rodada 170
```

### emails
Usage: `emails`

Aliases:
- `email`

Description: Returns the number of unread emails you have.

Return example:
```
Você tem 357 emails não lidos
```
```
Você tem 1 email não lido
```

### turnos
Usage: `turnos`

Description: Returns the number of moves (rounds) you currently have.

Return example:
```
13 turnos disponíveis
```
```
1 turno disponível
```

### dev
Usage: `dev`

Description: Executes commands for developers and returns raw data from CEOGAME's API. WARNING: Use this at your own risk.

Input: `Fill in function name:` the name of the function you want to call.

Example input: `getDadosPersonagem` - Will return the raw JSON data for your character

Return example:

getDadosPersonagem():
```
{'retorno': 'ok', 'rodada': '170', 'personagem': {'nome': 'Zeki', 'sobrenome': 'HVH', 'patrimonio': '615814720000.00', 'dinheiro': '5877150705.31', 'turnos': '14'}, 'fluxo_caixa': [{'rodada': '168', 'descricao': 'Rodada 168', 'valor': '5598967015.92', 'tipo': 'C'}, {'rodada': '168', 'descricao': 'Rodada 168', 'valor': '4546238733.53', 'tipo': 'D'}, {'rodada': '169', 'descricao': 'Rodada 169', 'valor': '1237619414.64', 'tipo': 'C'}, {'rodada': '169', 'descricao': 'Rodada 169', 'valor': '1010499602.36', 'tipo': 'D'}, {'rodada': '170', 'descricao': 'Rodada 170', 'valor': '1012417506.88', 'tipo': 'C'}, {'rodada': '170', 'descricao': 'Rodada 170', 'valor': '883927011.42', 'tipo': 'D'}], 'evolucao_patrimonial': [{'rodada': 168, 'descricao': 'Rodada 168', 'valor': '814720000.00'}, {'rodada': 169, 'descricao': 'Rodada 169', 'valor': '814720000.00'}, {'rodada': 170, 'descricao': 'Rodada 170', 'valor': '814720000.00'}], 'qtde_empresas': '65', 'dt_att_patrimonio': '2021-10-27 21:23:39', 'emails_nao_lidos': '999'}
```

**NOTE:** There won't be documentation for the subcommands of the `dev` command! Check source code for more information on this command.