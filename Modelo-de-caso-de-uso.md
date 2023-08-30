# 1. Identificação de Casos de Uso por Ator
**Usuários Finais**

1. Visualizar Horários de Coleta.
2. Receber Notificações de Coleta.
3. Visualizar Localização Atual do Caminhão.
4. Fornecer Feedback sobre o Serviço.
5. Atualizar Preferências de Notificação.

**Trabalhadores da Coleta**

1. Atualizar Horários e Rotas de Coleta.
2. Visualizar a rota.
# 2. Descrição Resumida dos Casos de Uso

**Usuários Finais:**

**Visualizar Horários de Coleta:** Os usuários podem acessar o aplicativo para ver os horários de coleta de lixo previstos para sua área.
**Receber Notificações de Coleta:** Os usuários 
recebem notificações 10 minutos antes do caminhão de lixo passar em sua área.
**Visualizar Localização Atual do Caminhão:** Os usuários podem visualizar a localização em tempo real do caminhão de coleta no mapa.
**Fornecer Feedback sobre o Serviço:** Os usuários podem fornecer feedback sobre a precisão dos horários, qualidade do serviço, etc.
**Atualizar Preferências de Notificação:** Os usuários podem definir suas preferências de notificação, como horários preferidos para receber alertas.

**Trabalhadores da Coleta:**

**Atualizar Horários e Rotas de Coleta:** Os trabalhadores podem atualizar os horários de coleta e rotas conforme necessário.
# 3. Caso de Uso Completo: Visualizar Horários de Coleta

**Descrição:**
O usuário final acessa o aplicativo e seleciona a opção "Visualizar Horários de Coleta". O sistema exibe uma lista de horários de coleta de lixo programados para a área do usuário. Os horários são organizados por dias da semana e tipos de resíduos. O usuário pode rolar a lista e verificar os horários detalhados.

**Ator Principal:** _Usuário Final_

**Pré-condições:**

O usuário está logado no aplicativo.
Os horários de coleta foram atualizados no sistema.

**Fluxo Básico:**

O usuário abre o aplicativo.
O usuário navega para a seção "Horários de Coleta".
O sistema recupera os horários de coleta programados para a área do usuário.
O sistema exibe a lista de horários organizados por dias da semana.
O usuário examina os horários de coleta para diferentes tipos de resíduos.
**Pós-condições:**

O usuário visualiza os horários de coleta programados para sua área.

**Fluxo Alternativo:**

Se não houver horários de coleta disponíveis, o sistema exibirá uma mensagem indicando que os horários ainda não foram definidos.

![Diagrama ITrash](https://github.com/mumuuh/ITrash/assets/30056875/f5907a87-8e6c-478f-8a84-fb8fa3d9dbd1)