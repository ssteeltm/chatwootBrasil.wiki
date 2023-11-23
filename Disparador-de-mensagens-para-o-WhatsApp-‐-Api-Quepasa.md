Este é o passo a passo de como utilizar corretamente o Disparador

***

Este disparador foi desenvolvido por Arthur Ferroni e Hugo Sampaio.

Baixe o workflow [Aqui]

Importe esse workflow em seu N8N:

![Captura de tela 2023-11-23 113701](https://github.com/ssteeltm/chatwootBrasil/assets/93339779/59c7d61a-4ac2-4034-8581-8d488eeda0b8)

## IMPORTANTE: ##
Com o workflow importado, nos nodes do tipo Postgres, será preciso configurar as credenciais da base de dados do chatwoot, caso não tenha criado ainda, crie uma usando os dados do .env do chatwoot e atualize as credenciais.

No nó Set chamado de Dados Contato, defina o nome, identificador e numero de telefone do contato do disparador que será criado:
![image](https://github.com/ssteeltm/chatwootBrasil/assets/93339779/dd4d229f-9a06-4ce1-b1e5-ccb1c8b0cc27)

Feito isso, os passos no N8N já estão finalizados. Vamos agora para o ChatWoot.

No chatwoot, crie uma nova caixa de entrada do tipo SMS. Selecione o provedor Bandwidth.
