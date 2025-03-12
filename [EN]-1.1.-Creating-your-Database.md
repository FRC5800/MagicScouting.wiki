Here’s the translation of the tutorial into English:

---

# Tutorial: Setting up a DB for MagicScouting DB

## What is a DB?
To ensure that all data is saved privately for each team, it is necessary to create a unique database for each group of users. This database will store all match information, which can later be viewed using the PowerBi template created by the team.

## Complete Guide

1. Navigate to: <https://drive.google.com/drive/folders/1rjdv8Olc_O8LjeJBZk3zRWYqJwuB2sh9?usp=drive_link>
2. Make a copy of both files from the link.
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/DB-step-2-new.png" alt="Step 2" width="80%"/>
  <br/><br/>
</div>
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/DB-step-3-new.png" alt="Step 3" width="80%"/>
  <br/><br/>
</div>

4. You can create a folder to store the files. We recommend naming it "Scouting DB [team-number]".
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/DB-step-4-new.png" alt="Step 4" width="80%"/>
  <br/><br/>
</div>

5. After storing the files, you should access the PitScouting form to set up the file that will store the responses.
  <div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/DB-step-5-new.png" alt="Step 5" width="80%"/>
  <br/><br/>
</div>

6. Once accessed, click "Cancel".
  <div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/DB-step-6-new.png" alt="Step 5" width="80%"/>
  <br/><br/>
</div>

7. Click on "Responses", then "Link to Sheets". Select the option to link via an existing spreadsheet.
  <div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/DB-step-7-new.png" alt="Step 5" width="80%"/>
  <br/><br/>
</div>

8. Select the spreadsheet that was copied to the drive.
  <div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/DB-step-8-new.png" alt="Step 5" width="80%"/>
  <br/><br/>
</div>

9. The spreadsheet will automatically open where the response data will be saved. Go to the "PitScouting" tab.
  <div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/DB-step-9-new.png" alt="Step 5" width="80%"/>
  <br/><br/>
</div>

10. Copy the entire first row of the "PitScouting" tab.
  <div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/DB-step-10-new.png" alt="Step 5" width="80%"/>
  <br/><br/>
</div>

11. Now go back to the responses tab and create a row ABOVE the existing rows.
  <div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/DB-step-11-new.png" alt="Step 5" width="80%"/>
  <br/><br/>
</div>

12. Then paste the row that was copied into the row you created. After this, your PitScouting data will be available in the app. Now, delete the "PitScouting" tab and rename the question tab to "PitScouting" (the app will search for a tab with this name).
  <div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/DB-step-12-new.png" alt="Step 5" width="80%"/>
  <br/><br/>
</div>

6. After setting up the PitScouting data, let's configure the database connection with the app. Click Extensions > App Scripts.
  <div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/DB-step-6.png" alt="Step 6" width="80%"/>
  <br/><br/>
</div>

7. In the new tab, click "Deploy".
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/DB-step-7.png" alt="Step 7" width="80%"/>
  <br/><br/>
</div>

8. Click "Manage deployments".
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/DB-step-8.png" alt="Step 8" width="80%"/>
  <br/><br/>
</div>

9. Click "Create deployment".
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/DB-step-9.png" alt="Step 9" width="80%"/>
  <br/><br/>
</div>

10. Click on the "Description" field > Type "sync".
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/DB-step-10.png" alt="Step 10" width="80%"/>
  <br/><br/>
</div>

11. Set the access to "Anyone".
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/DB-step-11.png" alt="Step 11" width="80%"/>
  <br/><br/>
</div>

12. Click "Deploy".
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/DB-step-12.png" alt="Step 12" width="80%"/>
  <br/><br/>
</div>

13. Click "Authorize access".
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/DB-step-13.png" alt="Step 13" width="80%"/>
  <br/><br/>
</div>

14. Click "Copy".
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/DB-step-14.png" alt="Step 14" width="80%"/>
  <br/><br/>
</div>

15. Click "Done".
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/DB-step-15.png" alt="Step 15" width="80%"/>
  <br/><br/>
</div>

16. Now, open MagicScouting > Click the three bars in the top-left corner > Click on "database" and paste the URL.
<div align="center">
  <img src="https://github.com/FRC5800/MagicScouting/blob/master/Images/DB-step-16.png" alt="Step 16" style="max-width: 300px"/>
  <br/><br/>
</div>