1. Drag and drop your .wav or .mp3 sound file into the Audio folder

2. Open the Prefab folder. Open Audio Manager.

3. In the Inspector on the right side, modify the size of the Sounds array to add your audio file.

4. 
    1. Drag and drop your sound file into the Clip variable
    2. Name your sound (Remember this for Step 5).
    3. Adjust the volume
    4. Choose if you want to loop the sound effect.

![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Screenshots/TutorialPictures/SoundTutorial.png)

5. Insert this line of code when you want to play your sound effect

``` csharp
// "Name" is the name of your sound from Step 4.2
FindObjectOfType<AudioManager>().Play("Name");
```