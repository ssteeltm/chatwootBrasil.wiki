# Este é o passo a passo de como utilizar corretamente o Disparador #

***

Este disparador foi desenvolvido por Arthur Ferroni e Hugo Sampaio.

# Configurando o workflow #

1 - Baixe o workflow [[Aqui]](https://github.com/ssteeltm/chatwootBrasil/blob/31cf40fb6a2fdeaed19cc387500f56dc25abface/Campanha_CW_Quepasa.json)

2 - Importe esse workflow em seu N8N:

![Captura de tela 2023-11-23 113701](https://github.com/ssteeltm/chatwootBrasil/assets/93339779/59c7d61a-4ac2-4034-8581-8d488eeda0b8)

#### # # ## ###  IMPORTANTE: ###  
Com o workflow importado, nos nodes do tipo Postgres, será preciso configurar as credenciais da base de dados do chatwoot, caso não tenha criado ainda, crie uma usando os dados do .env do chatwoot e atualize as credenciais.

3 - No nó Set chamado de Dados Contato, defina o nome, identificador e numero de telefone do contato do disparador que será criado:

![image](https://github.com/ssteeltm/chatwootBrasil/assets/93339779/8a3ed2dd-9d2e-4903-995f-c0d3c5d350a9)
![image](https://github.com/ssteeltm/chatwootBrasil/assets/93339779/d004bc87-9421-4370-b82a-80041f80c5ab)


4 - Feito isso, os passos no N8N já estão finalizados. Vamos agora para o ChatWoot.

# Configurando o chatwoot #

5 - No chatwoot, crie uma nova caixa de entrada do tipo SMS. Selecione o provedor Bandwidth.
   5.1 - Coloque as seguintes informações:
![image](https://github.com/ssteeltm/chatwootBrasil/assets/93339779/c9c4025e-c2d1-4ba2-b912-dcd32fc82a01)

6 -No item Chave API, coloque o ID da inbox onde está conectada a QuePasa. 
(é o número que está na URL - https://seu-dominio/app/accounts/{id-conta}/settings/inboxes/{id-inbox})

   6.1 - Se tiver mais de uma caixa da QuePasa e quiser ativá-la também, crie uma nova caixa de entrada do tipo do SMS do passo anteiror e altere a Chave de API para o novo ID.

7 - Feitos esses passos, sua instalação está pronta, volte no n8n e ative o workflow dessa automação.

# Funcionamento #

A cada 30 segundos o workflow do n8n buscará por campanhas com o status Ativo (0), ao encontrar, uma conversa será criada no contato definido na qual será mostrado o progresso da campanha, ao concluir é enviado o relatório e a mensagem de finalização da campanha, a automação concluirá essa campanha e agendará ela para o horário definido, os disparos são feitos a cada 25 segundos.

# Como criar uma campanha #

![image](https://github.com/ssteeltm/chatwootBrasil/assets/93339779/743f3de4-2e99-452f-b301-db2a1f08d553)

Defina:
   * Título da campanha
   * A mensagem
   * Selecione a caixa do Disparador 
   * O público que quer enviar (são utilizados os marcadores, adicione o marcador ao contato que quer enviar, selecione apenas **UM** marcador
   * O horário que será enviado (se definido antes do atual, será enviado imediato)
   * Para enviar algum anexo ao criar a campanha, use o item &anexo={link-do-anexo} USE NO FIM DA MENSAGEM(igual na foto).

# Relatório da campanha: #
![image](https://github.com/ssteeltm/chatwootBrasil/assets/93339779/66884465-594e-424a-a164-473cc8ddc7c9)


