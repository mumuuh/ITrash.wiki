# (TG1)
# Bem vindos a Wiki do projeto.
Aqui iremos falar sobre:
1. O problema ou oportunidade percebida;
2. A razão ou justificativa para esta demanda;
3. A descrição sucinta do produto de software que será produzido;
4. Identifique os clientes, usuários e demais envolvidos/impactados com o produto;
5. Identifique os principais critérios de qualidade para o produto.
## 1. O problema ou oportunidade percebida.

A coleta de lixo é uma atividade essencial para a limpeza urbana, mas muitas vezes é mal **planejada** ou **executada**, o que pode levar à geração de resíduos sólidos em locais inadequados, como calçadas, ruas e praças. Isso pode causar **problemas ambientais**, de **saúde pública** e de **estética urbana.**

## 2. A razão ou justificativa para esta demanda.

Um aplicativo de coleta de lixo pode ajudar a melhorar a eficiência do trabalho, tornando-o mais **previsível e coordenada**. Isso pode contribuir para a redução da sujeira da cidade e para a melhoria da **qualidade de vida** da população.

## 3. A descrição sucinta do produto de software que será produzido.
3. O aplicativo será desenvolvido para dispositivos móveis (iOS e Android) e contará com as seguintes funcionalidades:

3.1 **Cadastro de Usuários:**
Os usuários poderão criar contas pessoais no aplicativo, fornecendo informações como nome, endereço e preferências de notificação. Isso permitirá uma experiência personalizada e a entrega de alertas relevantes.

3.2 **Monitoramento de Coleta:**
O aplicativo exibirá um calendário com os horários de coleta de lixo previstos para a região do usuário. Os horários serão atualizados regularmente com base nas informações fornecidas pelo serviço de coleta.

3.3 **Notificações em Tempo Real:**
O aplicativo enviará notificações aos usuários com 10 minutos de antecedência antes da passagem do caminhão de lixo em sua área. Esses alertas ajudarão os moradores a lembrar de colocar o lixo para fora.

3.4 **Mapa de Localização:**
O aplicativo apresentará um mapa interativo que exibirá a localização atual do caminhão de lixo em tempo real. Os usuários poderão acompanhar o progresso do caminhão em direção à sua área.

3.5 **Feedback dos Usuários:**
Os usuários poderão fornecer feedback sobre a precisão dos horários de coleta, a qualidade do serviço e outras informações relevantes. Isso ajudará a melhorar continuamente a experiência do aplicativo.

## 4. Identifique os clientes, usuários e demais envolvidos/impactados com o produto.

Os principais clientes do aplicativo são os **usuários finais**, que são as pessoas responsáveis por colocar o lixo para fora. Outros envolvidos/impactados com o produto são os **trabalhadores da coleta de lixo**, que terão acesso ao aplicativo para visualizar suas rotas e cronogramas de trabalho.

## 5. Identifique os principais critérios de qualidade para o produto.

Os principais critérios de qualidade para o aplicativo são a **precisão, a confiabilidade e a usabilidade.** O aplicativo deve fornecer informações precisas sobre a **localização e o cronograma de coleta de lixo.** Também deve ser confiável e funcionar de forma consistente. Além disso, deve ser **fácil de usar e acessível a todos os usuários.**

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

# (TG2)
![](https://i.imgur.com/NhpR3uL.png)

Foi usada a modelagem conceitual para definir as entidades principais e seus atributos, e a modelagem de casos de uso para mostrar como essas entidades estão relacionadas aos casos de uso do sistema.

Link para o Wireframe interativo no Figma: [Clique aqui!](https://www.figma.com/proto/5tEkiIDRKmlsJZsLAcv8kK/ITrash-Wireframe?page-id=0%3A1&type=design&node-id=1-4&viewport=609%2C670%2C0.66&t=z0b5aRYJ4K48T7ba-1&scaling=scale-down&starting-point-node-id=1%3A4&mode=design)

# (TG3)

**Levantamento de Requisitos**

![](https://i.imgur.com/b7EQ65d.jpg)

# (TG4)

## **Diagrama de Sequência**

![](https://i.imgur.com/o4MYMYk.png)

## **Aplicação dos Padrões GRASP**

### Os seguintes padrões GRASP foram aplicados ao diagrama de sequência:

**Controller:** O usuário é o controlador do sistema, pois é ele quem inicia a aplicação, seleciona a opção "Visualizar Horários de Coleta" e navega pela lista de horários.

**Information Expert:** O banco de dados é o repositório de informações sobre os horários de coleta. Ele fornece essas informações à aplicação, que as exibe ao usuário.

**Creator:** A aplicação é responsável por criar a interface com o usuário e por solicitar informações ao banco de dados.

### Descrição de como os padrões foram aplicados e o motivo de sua utilização:

**Controller:** O usuário é o controlador do sistema, pois é ele quem inicia a aplicação e solicita as funcionalidades desejadas. Isso garante que o usuário tenha controle sobre o sistema e que suas ações tenham um impacto no sistema.

**Information Expert:** O banco de dados é o repositório de informações sobre os horários de coleta, pois é o local mais apropriado para armazenar essas informações.

**Creator:** A aplicação é responsável por criar a interface com o usuário e por solicitar informações ao banco de dados. Isso garante que a interface com o usuário seja criada de forma consistente e que as informações sejam obtidas da fonte correta.

# (TG5)

![](https://i.imgur.com/bC3B74i.png)

Interface do Usuário e Gerenciador de Localização: A Interface do Usuário está conectada ao Gerenciador de Localização porque precisa obter a localização atual do caminhão de lixo para exibir ao usuário.

Interface do Usuário e Gerenciador de Programação: A Interface do Usuário está conectada ao Gerenciador de Programação porque precisa obter a programação de coleta de lixo para exibir ao usuário.

Interface do Usuário e Gerenciador de Notificações: A Interface do Usuário está conectada ao Gerenciador de Notificações porque precisa enviar notificações para o usuário, por exemplo, quando o caminhão de lixo está se aproximando.

Gerenciador de Localização e Gerenciador de Programação: O Gerenciador de Localização está conectado ao Gerenciador de Programação porque o Gerenciador de Programação precisa saber a localização atual do caminhão de lixo para atualizar a programação de coleta.

Todos os componentes e Banco de Dados: Todos os componentes estão conectados ao Banco de Dados porque precisam armazenar e recuperar informações, como a programação de coleta, a localização do caminhão de lixo e as preferências do usuário.


# (TG6)
![image](https://github.com/mumuuh/ITrash/assets/30056875/e254df84-6aa9-4173-b134-b7208822d027)