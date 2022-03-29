## Etapas

### No Telegram: 
1. Crie um novo BOT com a ajuda do [BotFather](https://t.me/botfather). 
2. Guarde o AccessToken obtido após a criação do Bot, usaremos ele mais tarde.

3. Setando um ChatID de Destino: 
* **Primeira Opção**: Crie um grupo, insira o Bot que foi criado e envie uma mensagem neste mesmo grupo. Exemplo: "_Essa mensagem é para o meu Bot_".
* **Segunda Opção**: Envie uma mensagem diretamente para o Bot que foi criado. Exemplo: "_Essa mensagem é para você, meu Bot_".

[Mais informações sobre a Criação de Bots no Telegram](https://core.telegram.org/bots#3-how-do-i-create-a-bot)

### No AutoFBackup
1. Acesse o menu de Integrações, vá até a aba "**Notificações de Backups**" e habilite a opção "**Ativar Integração com o Telegram**".

![image](https://user-images.githubusercontent.com/54098626/160504894-f507ff38-d8de-4249-b987-129662ae5034.png)

2. Preencha o campo "**AccessToken Bot**": Informe o AccessToken obtido na criação do Bot (passo 1)

3. Clique no botão de ajuda para obter o Chat ID de Destino. Se tudo feito corretamente até aqui, o AutoFBackup obterá a última mensagem enviada ao seu Bot (ou seja, o processo realizado no passo 3). Através disso, é possível saber o ChatID de Destino.

![image](https://user-images.githubusercontent.com/54098626/160506485-0de7d341-f22c-412d-a998-8224f22dd202.png)

Se tudo ocorrer bem, você deve obter uma resposta semelhante a essa:

![image](https://user-images.githubusercontent.com/54098626/160506170-f1b1aa1f-4e2a-4b19-b6c5-d40a428bae7b.png)

4. Informe no campo "Chat ID Destino" o valor recebido na mensagem acima.

5. Por fim, após preencher os campos necessários, clique no botão de salvar no canto inferior direito.



## Configurações de Funcionamento

| Configuração | Descrição de Funcionamento | Mutável? | Informações Extras |
| --- | --- |  --- | --- |
| Ativar Integração com o Telegram | Para que a Integração esteja disponível para uso e os campos abaixo estejam editáveis, é necessário que essa configuração esteja habilitada. | Sim | |
| AccessToken Bot | O AccessToken obtido durante a criação do Bot no Telegram. | Não | **Para utilizar o botão de ajuda na obtenção do ChatID Destino, este campo deve estar preenchido.** | |
| ChatID Destino | O Chat no Telegram para qual o Bot criado enviará mensagens de notificação. | Sim | **Valores negativos geralmente simbolizam grupos, enquanto positivos simbolizam chats privados.** | |
| Receber o Log do Backup em ".txt" | O Log de Backup em formato .txt será enviado logo após a mensagem de êxito na criação do Arquivo de Backup. | Sim | **O Log de Backup apenas será enviado caso haja êxito na criação do Arquivo de Backup.** | Sim | |
| Receber Notificações em Casos de Erro ao Gerar o Arquivo de Backup (Log do Erro também) | Caso haja algum erro durante a criação do Arquivo de Backup, o log de erro (em .txt) para este processo será enviado logo após a mensagem de falha na Rotina de Backup. | Sim | |

## Sobre Configurações de Funcionamento Mutáveis 
**Configurações com "Mutável" igual a "Sim" podem ser sobrescritas para cada Arquivo de Rotina**. 
Veja mais sobre Como Criar Arquivos de Rotina em ...