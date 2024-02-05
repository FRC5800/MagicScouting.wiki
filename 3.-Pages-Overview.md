On this page, we will outline the key features on each page of the application

# Home Page

<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/overview-main-page.png" alt="Main Page"/>
  <br/><br/>
</div>

This is the first page you will see right after opening the application. In it, you can fill in the following fields: team number, match number, and team position in the arena. The Start button can only be pressed after filling in all three fields. The home page also features:
1. Menu Button: Opens application menu
2. Storage Button: Opens local data storage page 
3. Scanner Button: Activates the application’s QR code scanner


# Menu

<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/overview-menu.png" alt="Menu"/>
  <br/><br/>
</div>

The menu has 4 main itens
1. **Settings Tab**: Tab where you can configure the language, theme, and primary color of the application;
2. **Database Tab**: Tab where the link to the Sheets database should be entered;
3. **Usage Guide**: Link to this documentation on Github;
4. **About**: Tab providing a brief overview of the project.


## Settings

<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/overview-settings.png" alt="Menu"/>
  <br/><br/>
</div>

## Database

<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/overview-database.png" alt="Menu"/>
  <br/><br/>
</div>

# Storage

<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/overview-storage.png" alt="Armazenamento"/>
  <br/><br/>
</div>

The storage page serves as a repository for matches that have not been scanned or transmitted to the database. The visual representation above illustrates the page layout. Upon selecting the "Upload" button, the QR Code will be transmitted to the database. A successful action will be indicated by a green icon, while a failure will be denoted by a red icon. To scan the QR Code, click the "Scan" button, which will display the QR code on the screen. Subsequently, after scanning, utilize the trash can icon to erase the data. It's noteworthy that in the case of an upload, data deletion occurs upon exiting the page.

Should there be no matches stored, the page will present the following notification:

<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/overview-empty_storage.png" alt="Armazenamento"/>
  <br/><br/>
</div>

# QR Code Scanner

<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/overview-scanner.png" alt="Scanner"/>
  <br/><br/>
</div>

The MagicScouting application transmits match data via Wi-Fi. However, to mitigate connection issues during matches, it is advisable to disable internet access on both mobile devices and computers. To facilitate this, an integrated QR Code scanner has been implemented within the application. This approach ensures that only one individual needs to have an active internet connection to scan the QR Codes of other team members. The scanner page is conveniently located in the top-right corner of the home screen. Prior to initiating the scan, granting permission to access the device's camera is required. While conducting the scan, it is recommended to avoid presenting multiple QR Codes simultaneously to the camera to prevent potential issues.

# Scouting Pages

## Autonomous
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/overview-autonomous.png" alt="Página de autônomo"/>
  <br/><br/>
</div>

Starting the scouting, the initial page will be dedicated to the autonomous mode. Here, it will be possible to analyze the three scoring methods in autonomous:

1. Scoring through the **Speaker**
2. Scoring through the **Amp**
3. Scoring through the **Leave **action


## TeleOp

<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/overview-teleop.png" alt="Página de TeleOp"/>
  <br/><br/>
</div>

After the autonomous mode, the analysis shifts to the TeleOp mode. The TeleOp mode includes three scoring methods:

1. Scoring through the **Speaker**
2. Scoring through the **Amplified Speaker**
3. Scoring through the **Amp**

In addition to scoring, it is possible to get the team's **cycle time** — the duration required for the team to acquire a Game Piece (GP) and score it. Once the time is recorded, details can be provided regarding whether the cycle began with the GP on the **ground **or if it was picked up from the **source**.


# Endgame

<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/overview-endgame.png" alt="Página de EndGame"/>
  <br/><br/>
</div>

On the same page as the TeleOp mode, the EndGame analysis encompasses four aspects:

1. **High Notes**: The amount of High Notes successfully scored by the Human Player of the team (if in that position).
2. **Trap**: Records whether the team scored points in the Trap or not.
3. **OnStage**: Records whether the team successfully executed the OnStage action, additionally tallying the points obtained through Harmony.
4.** OnStage Cycle**: Measures the time needed for the team to be classified as OnStage, starting when the team moves towards the Stage to climb the chain.


## Additional Information
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/overview-info.png" alt="Página de funções"/>
  <br/><br/>
</div>
Following the TeleOp & EndGame page, you will be able to describe the roles played by the team during the match, with three primary functions: Attack, Defense, and Support.

1. **Attack**: A robot is classified as an attacker when its primary role in the game is scoring. Attacking robots are distinguished by their ability to score through the Speaker, as it is the primary source of points in the game.

2. **Defense**: A robot is labeled as a defender when its primary role in the game is to hinder the scoring of the opposing team.

3. **Support**: A robot is identified as support when its primary role in the game is to ensure that attackers can score with maximum effectiveness. Support robots are characterized by their ability to score through the Amp, maximizing the attacker's points through the Speaker.


  
***Note***: A single robot can perform more than one function per game. It is the responsibility of the scouter to analyze the robot and determine its functions accordingly.


# Final Page
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/overview-qrcode.png" alt="Scanner"/>
  <br/><br/>
</div>

Once the match scouting is complete, you will be directed to the upload page. At the top, you will find all the match data. Additionally, within this section, three buttons are available:

 QR Code: Displays the QR Code of the data, which can be scanned by another person.
Upload: Transmits the data to the database via Wi-Fi.
Store: Saves the data locally, accessible in storage.

After selecting one of the options, simply click the "Finish" button to return to the home page. Note: If you choose to scan the QR Code, refrain from storing or uploading the data to prevent duplication of information.

