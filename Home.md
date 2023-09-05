Welcome to the user.js_dummy.ver wiki!

Step 1:
Open Mozilla, type: about:support, scroll to where it says "Profile Folder" 
(if you arent using english, it should be the 2nd entry with a folder path. So the second text with "C:/user/something/something/something")
dont open it just yet. just know its there.

Step 1 Picture:
![kép](https://github.com/blynzdotdev/user.js_dummy.ver/assets/113904307/14599481-ad31-40cb-949a-14a759ff30a3)


Open a new page, type: about:profiles, click "create new profile" , name it "test" or whatever you want. I will go with "userjs"
(even if you already have a default, i recommend making one because if you mess up something not everything goes to the trash) 

Step 2:
Go to the page: "about:support" once again, to the place mentioned in step one. Open "Profile Folder", click the window and a new page launches.
there you will find, your CURRENT browser profile.

Go back 1 page, check if your current path is: \Local\Mozilla\Firefox\Profiles\ or similar.
it should be like this: (picture)
![kép](https://github.com/blynzdotdev/user.js_dummy.ver/assets/113904307/2c2d53fa-3da0-4629-9a24-dd5c07be6304)

you will find the newly created profile in that. mine is named "user_js" 

Step 3: download the compiled folder from the release of my repo. Open its contents.
Put the prefcleaner.bat, updater.bat, and user.js into that folder (with the name "userjs"). Dont bother if there is something already in it. just put in these 3.


----------------------------------------
Now, you should put into the file named user-override.js (coming soon)
!!Close firefox, read this page from phone or something else!!

Step 4: Assuming you have these items: "user.js" , "prefcleaner.bat" , "updater.bat" and "user-override.js" in 1 folder.
Run "updater.bat" in the folder. That will make all the "overrides" take action. 

Step 5: run prefsCleaner.bat
(if any of it fails, run the .bat as administrator).