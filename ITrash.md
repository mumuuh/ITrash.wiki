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
[![](https://ibb.co/HG3L3sc)](https://viewer.diagrams.net/index.html?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Diagrama%20TG2.drawio#R7Vttc9o4EP41fLmZZPzKy0cgaXs92sk1bdPel46Cha2LsDhZFMiv78qWMLZwQnIQ0%2BAZZmKtV5K1%2B%2Bw%2BXslpucPp8i1Hs%2BgDCzBtOVawbLkXLcexnZ4Ff6RklUn8rp8JQk4CpZQLrsk9VkLVL5yTACcFRcEYFWRWFI5ZHOOxKMgQ52xRVJswWpx1hkJsCK7HiJrSGxKIKJN2nU4uf4dJGOmZ7XYvuzNFWlmtJIlQwBYbIvey5Q45YyK7mi6HmErjabvc%2FLm6oaO79tv3fyf%2FoS%2BDvz5%2F%2FHqWDfbmKV3WS%2BA4Fs8eOupHd96nf4Y%2F3rOPP944489T1DlrZ0P%2FRHSu7PUlmbeGbqtvc8LUusVKGzNZkClFMbQGExaLa3XHgvY4IjQYoRWby0dMBBrf6dYgYpzcgz6icMsGAdzmQmHFacvRCKVDRhkHQczSCfJO13IwNQ3HCXS70qawS6IPaFlQHKFE6AdklKJZQm7TR5Ydp4iHJB4wIdhUKS0iIvD1DI2lzgIiQj6ImOrnVtbCXOBlCV6P%2BMZeAwYiDbMpFnwF%2FdQoOshWGoSqvcgRa3tKFm2gtdNVgaKCJFyPvJ7sEwQVikNY9Ho21ytO5%2FjmdN0ts7lWcTZEBeYxEnjA5nGQbKIPLjbWmYtSTD4Bnx0Dny0HvGDFMHLL7afo5CQODaSCg0QKNM7ucAlZW8CGKAljaFI8kd2khwnkkL4SCyaBkAAuYK5RqnPh5ZJPykZSxKDvhKZ5IiJBgGOJRSaQQLfrWJkxEovUiP4AfmDWoXXut3x48CG07bwNP6nOxZDFsBZEUpBhQPUCS2TvBbDVmcEErIZMezeAar1tAC1g5anA6FYAA08RoQ0y6kOG79SMDJ07N6AxIktMeENnL0Vnfolg7J7X8FkGTrshtJrSlm1tx%2ByxMJrtNJR2pNion9NcAxvvGEcgAddigRpmeyFms7tFqnF7TaWmIOpVpK8xC0jIsvwlI7pJXvtOXu6RE5tfgYxIprAGFzXhon5SMzcf%2BxxLUgtww2wvzWyuU6Kazo7MpnH0epmtahOyYbZDZ7Aj34R0eobPcRBinZPAZBELWYzoZS4FRwBQcaDckOuMmHRwarF%2FsRArlZvQXLCiPfGSiG8b19%2FlUOCqrHWhs0%2FaWOlGDOv9livK5vfNe3m3tKX7ZeuTi3pGrgHDsDkf4wcsqN6KIReH%2BDlcxjFFgvwsPt3e%2Feya5ddXkswhYO9NgpLGGqFbTIte09E9BsNhviW%2BpxCpGUAkbVRG6sVDEaUOUVXn1vro8tFIy5BcSQ5n1rnVtXrFjJ21dvaAGvyKpalyrcImkwSLQ%2BRtTRUbXrMNb6kcfSBHyeBNsji2n8AEh%2BJ4YNmCC%2B0tpOvuQLr7CyxzO9Q6%2F%2BPEneSXthjappO2sdzhnOTXyXI5s635qpLlDs1W7V3ZquK95Wm5ss85Wm0oKOSaqVTDr10ETrf0PUhJ3e09pA4X2fz7TclmyffKiDQLloeI1On2usUsfPREahZAJ06ktrs1durjUfNziJPnUbfEo2vSrItHPTNojr1atAu14rmzrh1rKhf1VsyR14ueY4TjFUuSOXkdHOc9HHjAcW6n1zl2VvPMov7EWc0rvUA6XbteWvPMM0X75GmttE%2Fvbnn3eFlaq7c8fN4maOeodkH1V2GHLyz%2Fn6fN6m2IAiTPBF4JsT1avHmuNoIKv7Oj3wb1muqt%2FHmqXdwGdaxOzTxnlm8nz3OeXTpu0C%2FVtfHc73fYVyrfaq%2FenF1priIPvwzN%2BeahxCujuUcP%2B7y2Ppn5XQ779GZPw3Laje1OieXcmjcp9YdCDctVV3PeFiftieWgmf%2BvchZ2%2BX98u5e%2FAA%3D%3D)
Foi usada a modelagem conceitual para definir as entidades principais e seus atributos, e a modelagem de casos de uso para mostrar como essas entidades estão relacionadas aos casos de uso do sistema.