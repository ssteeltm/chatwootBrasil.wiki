Este é o passo a passo de como utilizar corretamente o Disparador

***

Este disparador foi desenvolvido por Arthur Ferroni e Hugo Sampaio.

1 - Baixe o workflow [Aqui]

2 - Importe esse workflow em seu N8N:

![Captura de tela 2023-11-23 113701](https://github.com/ssteeltm/chatwootBrasil/assets/93339779/59c7d61a-4ac2-4034-8581-8d488eeda0b8)

## IMPORTANTE: ##
Com o workflow importado, nos nodes do tipo Postgres, será preciso configurar as credenciais da base de dados do chatwoot, caso não tenha criado ainda, crie uma usando os dados do .env do chatwoot e atualize as credenciais.

3 - No nó Set chamado de Dados Contato, defina o nome, identificador e numero de telefone do contato do disparador que será criado:
![image](https://github.com/ssteeltm/chatwootBrasil/assets/93339779/dd4d229f-9a06-4ce1-b1e5-ccb1c8b0cc27)

4 - Feito isso, os passos no N8N já estão finalizados. Vamos agora para o ChatWoot.

5 - No chatwoot, crie uma nova caixa de entrada do tipo SMS. Selecione o provedor Bandwidth.
   5.1 - Coloque as seguintes informações:
![image](https://github.com/ssteeltm/chatwootBrasil/assets/93339779/c9c4025e-c2d1-4ba2-b912-dcd32fc82a01)

6 -No item Chave API, coloque o ID da inbox onde está conectada a QuePasa. 
(é o número que está na URL - https://seu-dominio/app/accounts/{id-conta}/settings/inboxes/{id-inbox})

   6.1 - Se tiver mais de uma caixa da QuePasa e quiser ativá-la também, crie uma nova caixa de entrada do tipo do SMS do passo anteiror e altere a Chave de API para o novo ID.

7 - Feitos esses passos, sua instalação está pronta, volte no n8n e ative o workflow dessa automação.

# Funcionamento #

A cada 30 segundos o workflow do n8n buscará por campanhas com o status Ativo (0), ao encontrar, uma conversa será criada no contato definido na qual será mostrado o progresso da campanha, ao concluir é enviado o relatório e a mensagem de finalização da campanha, a automação concluirá essa campanha e agendará ela para o horário definido, os disparos são feitos a cada 25 segundos.
