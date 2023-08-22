# Create the source data
1. Mount the drive P: and extract the game data via the DayZ Tools:

![image](https://user-images.githubusercontent.com/1233021/209932153-08d04349-ae96-4a37-a885-591066fdbe84.png)

2. Create a source folder (DC_starter_clothing) in your workshop folder (wherever this might be – you can create it on your desktop etc.)

`D:\My DayZ working directory (Nitrado)\Workshops\DC_starter_clothing`

![image](https://user-images.githubusercontent.com/1233021/209932295-ddb8b9f3-7411-4543-a6f0-635765c77201.png)

3. Create a subfolder “data” 

`D:\My DayZ working directory (Nitrado)\Workshops\DC_starter_clothing\data`

4. Create sub-subfolders for different clothing types (headgear, tops, pants, etc.)

![image](https://user-images.githubusercontent.com/1233021/209932391-a9569188-fef0-468d-855b-87d25efab8aa.png)

5. Copy/paste the pictures:

5.1. Start Texture Viewer

![image](https://user-images.githubusercontent.com/1233021/209937481-1afb6c40-8b99-4f60-9b7c-b9aea8274a7d.png)

5.2. Open the required paa-files in volume P:/DZ/characters/headgear/data (e.g.) 

![image](https://user-images.githubusercontent.com/1233021/209932658-94e5e9e7-eefb-4071-ab19-3035daea49ad.png)

5.3. Save each file as png in your data folder (/headgear)

6. **Modify** the structure of the png files (e.g., using Paint.net), and save as a new file with a new name (e.g. adding a prefix like DC for 'Dovecote': DC_*.png). 

|You can directly open PAA files in Paint.net using that plugin: [PAATYPE.dll](https://p3dm.ru/soft/resource-extractors/10685-paa-pac-plugin-for-paintnet-v4020-net-47.html).|
| --- |
|I tested the RAR file with Bitdefender, and it is secure! The plugin works fine!|

**Watch out the size of the png files**: The size must be based on 2, so 1024 x 1024, 512 x 256, 64 x 256, etc. If the size is wrong, the image will appear in yellow/greenish.

White colored objects mean: The path to the rvmat (?) is incorrect.

![image](https://user-images.githubusercontent.com/1233021/209932884-f0594778-4f32-4097-83ef-84a67e187a77.png)

**For flags: Use the size of 512 x 256 (width x heigth)**

7. **Convert** the png-files into paa-files using the Texture Viewer (Do not just rename the file type!!):
7.1. Start Texture Viewer
7.2. Open the relevant png-file (e.g., drag&drop)
7.3. Save each file as paa in the workshop subfolder for the data type (e.g., Headgear)

![image](https://user-images.githubusercontent.com/1233021/209933003-dbe32e7b-99a6-40bc-87e8-aaecb0e1ed7f.png)

8. Create a new file config.cpp in the main folder.

![image](https://user-images.githubusercontent.com/1233021/209933042-83852579-ef8b-4c9a-8b06-adaf460a2343.png)

```cpp
class CfgPatches
{
	class DC_starter_clothing		// This has to be the same as the name of the workshop folder!!!
	{
		units[]={};
		weapons[]={};
		requiredVersions=1.0;
		requiredAddons[]=
		{
			"DZ_Characters",
			"DZ_Characters_Backpacks",
			"DZ_Characters_Pants",
			"DZ_Characters_Tops",
			"DZ_Characters_Shoes",
			"DZ_Gear_Containers",
			"DZ_Characters_Headgear",
			"DZ_Data"
		};
	};
};

class CfgVehicles
{
	class Clothing; 			// These class names have to be the class names as defined for the original objects!
	class TShirt_Black;
	class Hoodie_Grey;
	class BeanieHat_Black;
	class BeanieHat_Grey;
	class Jeans_Black;
	class Jeans_Grey;
	class Sneakers_Black;
	class Sneakers_White;
	class CourierBag;

	class DC_Starter_BeanieHat : BeanieHat_Black
	{
		displayName = "DC_Starter_BeanieHat";
		descriptionShort = "Dovecote - Starter Beanie Hat";
		scope=2;
		hiddenSelectionsTextures[]=
		{
			"DC_starter_clothing\data\headgear\DC_beaniehat_black_co.paa",
			"DC_starter_clothing\data\headgear\DC_beaniehat_black_co.paa",
			"DC_starter_clothing\data\headgear\DC_beaniehat_black_co.paa"
		};
	};
```

# Create the pbo file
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
Syncing file "data\headgear\DC_beaniehat_black_co.paa"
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

#Sign the pbo file
1. Start the **DS Utilities**

![image](https://user-images.githubusercontent.com/1233021/209935840-72b63af2-4fbb-4b35-a370-6a1db1c017d7.png)

![image](https://user-images.githubusercontent.com/1233021/209935855-ca727f12-6a07-4f96-8432-f07e50b62370.png)

2. Add the source directory

![image](https://user-images.githubusercontent.com/1233021/209935889-fa7a13dc-bb57-4ca5-891e-293451d18197.png)

3. Press 
![image](https://user-images.githubusercontent.com/1233021/209935899-183e2ced-c839-47a1-b81a-c71ee6a7c6d5.png)

![image](https://user-images.githubusercontent.com/1233021/209935913-1dab3364-96a5-433e-b10b-2abc825dde86.png)

![image](https://user-images.githubusercontent.com/1233021/209935927-e560f29f-6324-4ed5-855f-1ef0f267cd85.png)

#Create additional files
1. Create a new folder Files in the @-directory.

![image](https://user-images.githubusercontent.com/1233021/209936025-3fb80609-cad5-40c3-8784-83a6c8ad929e.png)

2. Add files on your demand, e.g., the **types.xml**

![image](https://user-images.githubusercontent.com/1233021/209936069-63aa7979-d5ce-453d-951a-b8aacab5c2b2.png)

**Types.xml** with the lifetime for each object (starting gear should disappear soon after dropping it, like 5 seconds)

```XML
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<types>
	<type name="DC_beaniehat_black">
		<nominal>0</nominal>
		<lifetime>5</lifetime>
		<restock>0</restock>
		<min>?</min>
		<quantmin>-1</quantmin>
		<quantmax>-1</quantmax>
		<cost>100</cost>
		<flags count_in_cargo="0" count_in_hoarder="0" count_in_map="=" count_in_player="0" crafted="0" deloot="0"/>
		<category name="clothes"/>
	</type>
</types>
```

I recommend adding an additional file listing the classnames, like **classnames.txt**
```DC_Starter_Jeans
DC_Starter_BeanieHat
DC_Starter_TShirt
DC_Starter_Sneakers

DC_Starter_Winter_Jeans
DC_Starter_Winter_Hoodie
DC_Starter_Winter_BeanieHat
DC_Starter_Winter_Sneakers

DC_ImpCourierBag
```

# Publishing the workshop

1. Run the Publisher

![image](https://user-images.githubusercontent.com/1233021/209937374-e8511bc3-060a-411f-b777-d6dbc78fea5e.png)

![image](https://user-images.githubusercontent.com/1233021/209936724-1dee7af8-bb1d-4e84-9123-841b3843a034.png)

2. Give the workshop a name or select a workshop to be updated (like in that example).
3. Select the Files (that is the @folder!)

![image](https://user-images.githubusercontent.com/1233021/209936756-e3e8194c-e065-499b-b577-2bd816912caf.png)

![image](https://user-images.githubusercontent.com/1233021/209936769-649a017c-fee7-4683-8f30-b9b76039566b.png)

![image](https://user-images.githubusercontent.com/1233021/209936777-3a19316e-58d5-407a-b8b0-23ea9f9ef95c.png)

Press ![image](https://user-images.githubusercontent.com/1233021/209936800-8f0ecaa6-3f8a-418c-be69-ac647811b852.png)

![image](https://user-images.githubusercontent.com/1233021/209936821-d53ab11e-2770-4bcc-9452-8b2bf9846bea.png)

![image](https://user-images.githubusercontent.com/1233021/209936832-43337261-d414-4a32-a32c-c98c421e23d5.png)

# Create your own custom flag (and armbands)

The value of that variable has to be the same as the class name of the flag (and the armband), like: 

	Armband_YOURNAME
	Flag_YOURNAME
	color="YOURNAME"

**The size of the PAA-file for the flag has to be 512 x 256 (width x heigth)!**

![image](https://github.com/GarageMan/create-custom-clothing/assets/1233021/4ee121fc-0540-4505-a28c-5635f5a464f0)


## The flag code

```cpp
	class Flag_Base;
	class Flag_Dovecote: Flag_Base							// the name of the Flag_ has to be the same as the value of color!
	{
		displayName = "Dovecote flag";
		descriptionShort = "A Dovecote branded flag that can be attached to a flag pole.";
		color = "Dovecote";									// the name of the Flag_ has to be the same as the value of color!
		scope = 2;
		hiddenSelectionsTextures[] = 
		{
			"DovecoteModPack\gear\camping\DC_flag.paa"
		};
	};
```

![image](https://github.com/GarageMan/create-custom-clothing/assets/1233021/f92ed5e6-1cf1-462f-a3cd-e5c880d082c7)


## The armbands

To craft armbands from the custom flag, the following has to be added:

```cpp
	class Armband_ColorBase;
	class Armband_Dovecote: Armband_ColorBase				// the name of the Armband_ has to be the same as the Flag_!
	{
		scope = 2;
		visibilityModifier = 0.94999999;
		color = "Dovecote";						// the name of the Armband_ has to be the same as the value of color!
		hiddenSelectionsTextures[]=
		{
			"DoveCoteModPack\gear\camping\DC_flag.paa",		// 9x the same entry, why ever ;-)
			"DoveCoteModPack\gear\camping\DC_flag.paa",
			"DoveCoteModPack\gear\camping\DC_flag.paa",
			"DoveCoteModPack\gear\camping\DC_flag.paa",
			"DoveCoteModPack\gear\camping\DC_flag.paa",
			"DoveCoteModPack\gear\camping\DC_flag.paa",
			"DoveCoteModPack\gear\camping\DC_flag.paa",
			"DoveCoteModPack\gear\camping\DC_flag.paa",
			"DoveCoteModPack\gear\camping\DC_flag.paa"
		};
	};
```

![image](https://github.com/GarageMan/create-custom-clothing/assets/1233021/f3d6316b-34fb-4311-bec6-74d4e86876d7)

![image](https://github.com/GarageMan/create-custom-clothing/assets/1233021/39b8609c-8eeb-484c-8714-d0203529f9f1)






