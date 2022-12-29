# DayZ, create custom clothing
## Create the source data
1. Mount the drive P: via the DayZ Tools:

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

5.2. Open the required paa-files in volume P:/DZ/characters/headgear/data (e.g.) 

![image](https://user-images.githubusercontent.com/1233021/209932658-94e5e9e7-eefb-4071-ab19-3035daea49ad.png)

5.3. Save each file as png in your data folder (/headgear)

6. **Modify** the structure of the png files (e.g., using Paint.net), and save as a new file with a new name (e.g. adding a prefix like DC for 'Dovecote': DC_*.png). 

**Watch out the size of the png files**: The size must be based on 2, so 1024x1024, 512x512, etc. If the size is wrong, the image will appear in yellow/green in DayZ!

![image](https://user-images.githubusercontent.com/1233021/209932884-f0594778-4f32-4097-83ef-84a67e187a77.png)

7. **Convert** the png-files into paa-files using the Texture Viewer (Do not just rename the file type!!):
7.1. Start Texture Viewer
7.2. Open the relevant png-file (e.g., drag&drop)
7.3. Save each file as paa in the workshop subfolder for the data type (e.g., Headgear)

![image](https://user-images.githubusercontent.com/1233021/209933003-dbe32e7b-99a6-40bc-87e8-aaecb0e1ed7f.png)

8. Create a new file config.cpp in the main folder.

![image](https://user-images.githubusercontent.com/1233021/209933042-83852579-ef8b-4c9a-8b06-adaf460a2343.png)

```XML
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


