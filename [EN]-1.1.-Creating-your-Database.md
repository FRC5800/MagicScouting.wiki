# Tutorial: Setup Database for MagicScouting

## What is a DB?

To ensure that all data is saved privately for each team, it is necessary to create a dedicated database for each user group. This database will store all match information, which can later be viewed using the Power BI template created by the team.

## Complete Guide

1. Navigate to: <https://drive.google.com/drive/folders/1rjdv8Olc_O8LjeJBZk3zRWYqJwuB2sh9?usp=drive_link>
2. Create a folder and place copies of both files from the link.

3. After storing the files, you must access the PitScouting form to configure the file that will store the responses  
  <div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/RepoImages/DB-step-3.png" alt="Step 3 Image" width="80%"/>
  <br/><br/>
</div>

4. When accessing it, if a warning appears, click "Cancel"  
  <div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/RepoImages/DB-step-4.png" alt="Step 4 Image" width="80%"/>
  <br/><br/>
</div>

5. Click on the "Responses" tab, then on "Link to Sheets". Select the option to link using an existing spreadsheet  
  <div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/RepoImages/DB-step-5.png" alt="Step 5 Image" width="80%"/>
  <br/><br/>
</div>

6. Select the spreadsheet that was copied in your Drive  
  <div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/RepoImages/DB-step-6.png" alt="Step 6 Image" width="80%"/>
  <br/><br/>
</div>

7. The spreadsheet will automatically open where the response data will be saved. Access the "PitScouting" tab  
  <div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/RepoImages/DB-step-7.png" alt="Step 7 Image" width="80%"/>
  <br/><br/>
</div>

8. Copy the ENTIRE first row of the "PitScouting" tab and return to the responses page  
  <div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/RepoImages/DB-step-8.png" alt="Step 8 Image" width="80%"/>
  <br/><br/>
</div>

9. Create a row ABOVE the existing rows and then paste the copied row into the newly created row  
  <div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/RepoImages/DB-step-9_1.png" alt="Step 9.1 Image" width="80%"/>
  <br/><br/>
</div>
  <div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/RepoImages/DB-step-9_2.png" alt="Step 9.2 Image" width="80%"/>
  <br/><br/>
</div>

10. Now, delete the "PitScouting" tab and rename the questions tab to "PitScouting" (the app will look for a tab with this name). After that, your PitScouting data will be available in the app

11. After configuring the PitScouting data, let’s configure the database connection with the App. Click Extensions > App Scripts  
  <div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/RepoImages/DB-step-11.png" alt="Step 11 Image" width="80%"/>
  <br/><br/>
</div>

12. In the new tab, click "Deploy"  
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/RepoImages/DB-step-12.png" alt="Step 12 Image" width="80%"/>
  <br/><br/>
</div>

13. Click "Manage deployments"  
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/RepoImages/DB-step-13.png" alt="Step 13 Image" width="80%"/>
  <br/><br/>
</div>

14. Click "Create deployment"  
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/RepoImages/DB-step-14.png" alt="Step 14 Image" width="80%"/>
  <br/><br/>
</div>

15. Click the "Description" field > Type "sync"  
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/RepoImages/DB-step-15.png" alt="Step 15 Image" width="80%"/>
  <br/><br/>
</div>

16. Set access to "Anyone"  
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/RepoImages/DB-step-16.png" alt="Step 16 Image" width="80%"/>
  <br/><br/>
</div>

17. Click "Deploy"  
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/RepoImages/DB-step-17.png" alt="Step 17 Image" width="80%"/>
  <br/><br/>
</div>

18. Click "Authorize access"  
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/RepoImages/DB-step-18.png" alt="Step 18 Image" width="80%"/>
  <br/><br/>
</div>

19. Click "Copy"  
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/RepoImages/DB-step-19.png" alt="Step 19 Image" width="80%"/>
  <br/><br/>
</div>

20. Click "Done"  
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/RepoImages/DB-step-20.png" alt="Step 20 Image" width="80%"/>
  <br/><br/>
</div>

21. Now, open MagicScouting > Click on the Settings tab > Scroll down to the "Database" section and paste the URL  
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/RepoImages/DB-step-21.png" alt="Step 21 Image" style="max-width: 300px"/>
  <br/><br/>
</div>
