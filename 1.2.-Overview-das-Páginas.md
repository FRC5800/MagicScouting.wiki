Nesta página descreveremos as principais funções presentes em cada página do aplicativo

# Página Principal

<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/overview-main-page.png" alt="Main Page"/>
  <br/><br/>
</div>

Será vista logo após a abertura do aplicativo. Nela é possível preencher os campos de: número de equipe, número da partida e posição da equipe na arena. O botão de **Iniciar** só poderá ser pressionado após o preenchimento dos três campos.
A página inicial também conta com:

1. Botão de **Menu**: Abre o menu do aplicativo;
2. Botão de **Armazenamento**: Abre a página de armazenamento dos dados localmente;
3. Botão de **Scanner**: Abre o scanner de QR Code do aplicativo.

# Menu

<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/overview-menu.png" alt="Menu"/>
  <br/><br/>
</div>

O menu conta com 4 itens principais:

1. Aba de **Configurações**: Aba onde é possível configurar o idioma, tema e cor primária do aplicativo;
2. Aba de **Banco de Dados**: Aba onde deve ser colocado o link do banco de dados do sheets;
3. **Guia de Uso**: Link para esta documentação no Github;
4. **Sobre**: Aba contando brevemente sobre o projeto.

## Configurações

<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/overview-settings.png" alt="Menu"/>
  <br/><br/>
</div>

## Database

<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/overview-database.png" alt="Menu"/>
  <br/><br/>
</div>

# Armazenamento

<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/overview-storage.png" alt="Armazenamento"/>
  <br/><br/>
</div>

A página de armazenamento é onde as partidas ficam armazenadas caso não sejam escaneadas ou enviadas para a DB. A imagem acima mostra o layout da página. Quando clicado o botão de "Upload", o QR Code será enviado para o banco de dados. Caso a ação seja um sucesso, o ícone ficará verde, caso falha, ficará vermelho. Caso seja necessário escanear o QR Code, basta clicar no botão "Escanear", onde será mostrado o código na tela. Depois de escanear, clique na lixeira para apagar os dados (caso seja feito upload, os dados serão apagados ao sair da página).

Caso não hajam partidas armazenadas, a página mostrará o aviso abaixo:

<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/overview-empty_storage.png" alt="Armazenamento"/>
  <br/><br/>
</div>

# QR Code Scanner

<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/overview-scanner.png" alt="Scanner"/>
  <br/><br/>
</div>

O aplicativo MagicScouting envia os dados das partidas a partir do Wi-Fi. Porém, para evitar problemas de conexão durante as partidas, é recomendado que a internet dos celulares e computadores sejam desligadas durante as partidas. Para isso, criamos um scanner de QR Codes embutido no aplicativo. Para que apenas uma pessoa precise estar com a internet ligada e escanear os QR Codes dos outros membros.
A página de scanner está disponível no canto superior direito da página inicial. Antes de iniciar o scan, será necessário a permissão para usar a câmera do dispositivo. Durante o scan, evite colocar diversos QR Codes ao mesmo tempo na câmera, para evitar problemas.

# Scouting Pages

## Autonomous
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/overview-autonomous.png" alt="Página de autônomo"/>
  <br/><br/>
</div>

Após o início do scouting, a primeira página será relacionada ao modo autônomo, onde será possível analisar as 3 formas de pontuação presentes no autônomo: 
1. Pontuação no **Speaker**
2. Pontuação no **Amp**
3. Pontuação por meio do **Leave**

## TeleOp

<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/overview-teleop.png" alt="Página de TeleOp"/>
  <br/><br/>
</div>

Depois do modo autônomo, será possível analisar o modo *TeleOp*. O modo TeleOp conta com 3 formas de pontuação:
1. Pontuação no **Speaker**
2. Pontuação no **Speaker Amplificado**
3. Pontuação no **Amp**
Além da pontuação, é possível anotar o **tempo de ciclo** da equipe, ou seja, o tempo necessário para a equipe pegar uma GP (Game Piece) e pontuá-la. Depois de contabilizado o tempo, é possível descrever se o ciclo foi iniciado com a GP no chão ao pega na Source.

# Endgame

<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/overview-endgame.png" alt="Página de EndGame"/>
  <br/><br/>
</div>

Presente na mesma página do modo TeleOp, o EndGame conta com 4 formas de análise:
**1. High Notes**: A quantidade de High Notes acertadas pelo Human Player da equipe (caso ele esteja nesta posição);
2. **Trap**: Contabiliza se a equipe fez ou não o ponto na Trap;
3. **OnStage**: Contabiliza se a equipe realizou o OnStage com sucesso ou não, além de contabilizar os pontos obtidos pela Harmony;
4. **Ciclo de OnStage**: contabiliza o tempo necessário para a equipe ser classificada como OnStage, se inicia quando a equipe se dirige ao Stage para subir na chain.

## Informações Adicionais
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/overview-info.png" alt="Página de funções"/>
  <br/><br/>
</div>
Logo após a página de TeleOp & EndGame, será possível descrever as funções desempenhadas pela equipe durante a partida, sendo as funções três: Ataque, Defesa e Suporte.

* **Ataque**: robô será caracterizado como atacante quando sua principal função no jogo for a da *pontuar*. Robôs atacantes são marcados pela capacidade de pontuar no **Speaker**, pois é a maior fonte de pontos do jogo;
* **Defesa**: robô será caracterizado como defensor quando sua principal função no jogo for a de *atrasar a pontuação* do time adversário;
* **Suporte**: robô será caracterizado como suporte quando sua principal função no jogo for a de garantir que os atacantes possam pontuar com máxima efetividade. Robôs de suporte são caracterizados pela capacidade de pontuar no **Amp**, pois ele maximiza a pontuação do atacante no Speaker.
  
***Observação:*** Um mesmo robô pode realizar mais de uma função por jogo, cabe ao scouter analisar o mesmo e decidir suas funções.

# Página Final
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/overview-qrcode.png" alt="Scanner"/>
  <br/><br/>
</div>

Depois de feito o scouting da partida, você será levado para a página de upload. Na parte de cima você verá todos os dados da partida. Além disso, dentro dela, você terá três botões:
1. **QR Code**: Mostra o QR Code dos dados, que pode escaneado por outra pessoa;
2. **Upload**: Realiza upload dos dados para a DB por meio de Wi-Fi;
3. **Armazenar**: Guarda os dados localmente, que podem ser acessados no armazenamento.
Depois de seleciona uma das opções, basta clicar no botão "**Concluir**" para ser levado novamente a página inicial.
***Observação:*** Se você optar pela scan do QR Code, não armazene ou faça upload dos dados, para evitar dados repetidos.