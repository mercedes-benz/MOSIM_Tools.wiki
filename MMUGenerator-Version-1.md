# MMUGenerator

## Overview

The  MMU  Generator  is  a  Unity  package,  which  helps  to  easily  develop  and  deploy  MMUs  without needing to take care about the complexity of handling Unity and C# development files. It is important to note, the currently available Adapters only support auto-generated MMUs with a version below or equal to Unity Version 2018.3.4f1. It is therefore recommended to use Unity Version 2018.3.4f1. Later version are currently not supported by the Adapter and will lead to errors.

## Setup

To install please create an empty project and import the provided MMU Generator package. 
After having imported the package, you should have the following files in your Assets folder.

![image](uploads/816fb21d3c5423a9afc08132d91ed9d9/image.png)

Before going on. Please check your player settings within your Unity project. As illustrated in the image below, the API compatibility Level should be set to .Net4.x.

![image](uploads/454140180fde20fec39fddee7a57e521/image.png)


## Exemplary Workflow

To start, please go to the resources folder and drag the Tpose Avatar to your empty scene. Now the scene should look like the following image: 

![image](uploads/7a9fc32a884a08cf022b854e3399f014/image.png)

Next, please rename the tpose GameObject to your desired MMU name. This avatar now serves as a base for your future MMU. To setup your MMU please click in the Scene Hierarchy window of the renamed MMU (in our case TestMMU).

![image](uploads/dddcf86014dc9de2dfada3a439f34541/image.png)

Now please right click on your Avatar, and a context menu should appear. Please select the SetupMMU item.

![image](uploads/3da3c0f3759417d617273f238039ec9f/image.png)

Now you should see the following window:

![image](uploads/c563064f4e10be8e54fa8a3771d3aa2e/image.png)

In here, you can define the meta information of the MMU such as the name, motion type author and description. Since the MMUGenerator automatically generates source code for you, you can optionally specify which kind of source code should be auto-generated. By default only the source code using a base class template is provided. If you plan to strongly use the animator in your MMU, please check the Use Animator template as well. After having specified your desired options, next, please click on create structure. If everything was successful, the next window should appear.

![image](uploads/4b086a5e362e9560f42768718576ea20/image.png)

Next, please click the Setup Components button. Within the Setup Components process, all available scripts and information such as joint mappings are automatically generated. Moreover, if create prefab is enabled, a prefab of your MMU is generated (strongly recommended).

![image](uploads/2762d9ff4e6da93025eb2d9c45c5908a/image.png)

After the setup of the components the following window should appear:

![image](uploads/6c0e2b48a76f6e789f88f7eedff43292/image.png)

Now you should see a new folder in your Assets folder with the name of your defined MMU (in our case TestMMU).

![image](uploads/bc7e8464ed32d2201a381b38f26ede69/image.png)

By opening the folder the following files can be seen.

![image](uploads/9a5fc399f386f88534c6e59722539821/image.png)

In particular, the TestMMU prefab has been created which contains the avatar, an auto-generated MMUScript and the set up components. Moreover, a description file was automatically generated. If you have custom scripts, which you want to add to the MMU, please add them to the scripts folder. Same applies for custom dependencies of the MMU, these should be analogously included in the Dependencies folder.
Investigating the generated prefab/MMU in the scene, it can be encountered that a MMU script was automatically generated (in our case TestMMU).

![image](uploads/dae5fb1abdafb4c6204d60ff9695d2c6/image.png)

By opening the TestMMU script with Visual Studio you can edit the auto-generated code.

![image](uploads/b9047b7454cee6c72fb5fe968ad7136a/image.png)

In particular, all Unity components can be accessed within the script.
If you utilized the animator template, you can now just create an animation controller with an animation clip in Unity and drag it to the Animator of the TestMMU.

![image](uploads/4e00b8da14dba3028be41ad7e3544697/image.png)

The auto-generated code now plays back the Animations as defined in the Animation Controller (testController). Please ensure remove the “throw new System.NotImplementedException();” from the code in the assign instruction method. In here, the animator should be parametrized from code.

To finally export your MMU, please rightclick on the generated prefab in your MMU folder. The following context menu should appear.

![image](uploads/728c23236e1e396d906e64e425f06521/image.png)

Now select export MMU. The following window should appear.

![image](uploads/0723614141657ed0a298b1edb3aadbf3/image.png)

Please fill out the missing information and click on expert. Now you must choose the desired export location. Now the asset bundles are build and a .dll containing your scripts and source code is automatically created. If successful, the folder containing your created zip archive will be opened and the following window will be shown.

![image](uploads/dab6507781548830f11b2061797be2a1/image.png)

For utilization of the MMU please create a new folder in the MMIEnvironment MMUs folder (e.g. MMUs/TestMMU/). Please extract the content of the created zip archive into the respective folder. Congratulations, you have created your first MMU! The MMU can now be utilized by the target engine using your defined motion type.


## Debugging the MMU
The MMUGenerator provides the possibility to debug the developed MMU within the Unity environment.
To do this the MMU Adapter (script) is provided.
This script automatically hosts a (virtual) adapter which connects to the framework.
To enable this functionality simply add the MMU Adapter script to the MMU GameObject.

![image](uploads/0ed487f1a6930229beaa1f65687ed5f7/image.png)

Once added, please ensure that the MMU environment/launcher is running.
Afterwards, enter the Unity play mode.

{{image.png}}

The new MMU should now actively register at the MMI register/launcher.
Now, the MMU can be accessed from any target engine using the defined motion type.

![image](uploads/fb62a22737b8e7e66739cfe94b5e46f3/image.png)

## Known Issues