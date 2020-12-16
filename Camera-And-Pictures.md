# Adding camera scripts to Unity project

The newest version of Camer script set is placed in the Next cloud\MOSIM\85-Software\Task editor
1. Copy the **Photobooth** and **Timeline** folders to the assets folder of your project.
1. To the **Main Camera** add the **Camera Timeline Combo** script to gain access to cinematic camera movements and ability to store camera positions for fast switching between those camera views.
1. To the **Scene** object add script called **Photobooth Script Scene Gen**

# Using thumbnail generator


1. Check that **High Level Task Editor** script is linked to a high level task editor web service.
1. Check that all your scene objects that should be active in the framework have **MMI Scene Object** attached.
1. For part objects select **Type** - **Part** in the **MMI Scene Object**
1. Select your **Scene** object and click **Build picture database** button on the **Photobooth Script Scene Gen** - this will take a series of photos of all **MMI Scene Objects** marked as **Parts**
1. Once the script finishes you can click **Update parts** on the **High Level Task Editor** script to upload thumbnails to the associated project on task editor web service.