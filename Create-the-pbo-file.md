1. Create a new folder @DC_SC in your workshop folder. This will be the folder you will upload to Steam later.
2. Create a text file in that folder with some notes about your mod (usage, license, etc.)
3. Create a subfolder called **Addons**

![image](https://user-images.githubusercontent.com/1233021/209933709-20c47d47-98d6-4dfc-8a0d-858e24b3686a.png)

4. Start the **DayZ Tools**

4.1 Run the **Addon Builder**

![image](https://user-images.githubusercontent.com/1233021/209933788-a014b4cf-784a-4570-8726-6ce5bba0bb0c.png)

![image](https://user-images.githubusercontent.com/1233021/209933802-a83eb389-7ab6-4f0c-b05d-a5f2a60654c8.png)

4.2 Select the source directory

![image](https://user-images.githubusercontent.com/1233021/209933826-d912dfdc-375c-4ecd-a596-a65b6b2f3ff6.png)

4.3 Select the destination directory

![image](https://user-images.githubusercontent.com/1233021/209933852-66beb157-c768-47f8-abac-22d49ef8d611.png)

![image](https://user-images.githubusercontent.com/1233021/209933862-8fce52f5-c270-4bf4-ad16-e4a8aa3b6ed1.png)

5. Click 
![image](https://user-images.githubusercontent.com/1233021/209933877-656fe550-5d04-4709-9b72-6febf99dbf05.png)

You should see an output like:
```
--------------------
       Binarize -      found: 'D:\Games\steamapps\common\DayZ Tools\bin\Binarize\binarize.exe'.
     CfgConvert -      found: 'D:\Games\steamapps\common\DayZ Tools\bin\CfgConvert\CfgConvert.exe'.
     DsSignFile -      found: 'D:\Games\steamapps\common\DayZ Tools\bin\DsUtils\DSSignFile.exe'.
       FileBank -      found: 'D:\Games\steamapps\common\DayZ Tools\bin\PboUtils\FileBank.exe'.
--------------------
Builder starting...
Clearing temp folder. [temp=]=C:\Users\lutz-\AppData\Local\Temp\dc_starter_clothing
Done.

Syncing folders... [source]=D:\My DayZ working directory (Nitrado)\Workshops\DC_starter_clothing, [sync]=C:\Users\lutz-\AppData\Local\Temp\dc_starter_clothing
Syncing file "data\backpacks\DC_bp_improvised_co.paa"
File sync done
Syncing file "data\headgear\DC_beaniehat_black_co.paa"
File sync done
Syncing file "data\headgear\DC_beaniehat_grey_co.paa"
File sync done
Syncing file "data\pants\DC_jeans_black_co.paa"
File sync done
Syncing file "data\pants\DC_jeans_grey_co.paa"
File sync done
Syncing file "data\shoes\DC_sneakers_black_co.paa"
File sync done
Syncing file "data\shoes\DC_sneakers_white_co.paa"
File sync done
Syncing file "data\tops\DC_hoodie_grey_co.paa"
File sync done
Syncing file "data\tops\DC_tshirt_black_co.paa"
File sync done
Done.

Converting configs ...
 - Converting cfg "D:\My DayZ working directory (Nitrado)\Workshops\DC_starter_clothing\config.cpp"
 - Converting cfg "C:\Users\lutz-\AppData\Local\Temp\dc_starter_clothing\config.txt"
Converting done.
Done.


Binarizing ...
Done.


Deleting empty folders in "C:\Users\lutz-\AppData\Local\Temp\dc_starter_clothing"
Done.

Binarizing texture headers...
Done.

Packing "C:\Users\lutz-\AppData\Local\Temp\dc_starter_clothing"...
Done.

Copying PBO. [source]=C:\Users\lutz-\AppData\Local\Temp\DC_starter_clothing.pbo, [dest]=D:\My DayZ working directory (Nitrado)\Workshops\@DC_SC\DC_starter_clothing.pbo
Done.

Build Successful


Ready
```

![image](https://user-images.githubusercontent.com/1233021/209934777-cacd674d-3d61-4800-9c35-0c93535eb0a8.png)

![image](https://user-images.githubusercontent.com/1233021/209934961-c461dbff-f363-49e4-921f-107e704b763a.png)

You can open any pbo-file using the [PBO Manager v1.4 beta](https://native-network.net/downloads/file/6-pbo-manager-v1-4-beta/)

![image](https://user-images.githubusercontent.com/1233021/209934799-49070ee1-5d42-4e40-8368-36690df1fd98.png)

(This is the content of our current 'Starting Clothing Set' for our servers as an example)