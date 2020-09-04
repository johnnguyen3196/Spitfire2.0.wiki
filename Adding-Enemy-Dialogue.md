# Adding Dialogue

1. Open the Prefabs folder. Open the DialogueManager.
2. Check the Enemy Dialogues array in the Inspector on the right. 
    * If you want to add dialogue to a **New** enemy, modify the size of the array. Modify the "Name" element to the name of your EnemyPlane.
    * If you want to modify dialogue for an **Existing** enemy, expand the array element.

(For this tutorial I will be creating dialogue for my new FW190 enemy plane)

![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Screenshots/TutorialPictures/DialogueTutorial/Tutorial1.png)

3. To add dialogue, modify the size of the Dialogue array. Add your dialogue.

![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Screenshots/TutorialPictures/DialogueTutorial/Tutorial2.png)

# Using the DialogueManager

### Create(GameObject target, string text)
Produces a text bubble that will attach to "target" with "text"

Input parameters:
* GameObject target: The GameObject that you Instantiated.
* string text: The words you want in the text bubble

Example Usage:

``` csharp
    //Find the player GameObject
    GameObject player = GameObject.Find("player");
    //Have a text bubble saying "Hello World" attached to the player GameObject
    FindObjectOfType<DialogueManager().Create(player, "Hello World!");
```

### CreateRandomSpawnEnemyText(GameObject target, string EnemyPlaneName, int percentage)
Produces a text bubble with a random piece of text assigned to "EnemyPlaneName" "percentage" of the time.

Input parameters:
* GameObject target : The GameObject that you Instantiated.
* string EnemyPlaneName: EnemyPlane._name.
* int percentage : Chance of creating the text bubble on the GameObject

``` csharp
FindObjectOfType<DialogueManager>().CreateRandomSpawnEnemyText(GameObject target, string EnemyPlaneName, int percentage);
```

Example usage:

``` csharp
        GameObject go = null;
        //Instantiate the GameObject
        go = Instantiate(Prefab, spawnPosition, Quaternion.identity);
        //Get the EnemyPlane script from the GameObject for the "name" of the enemy
        EnemyPlane plane = go.GetComponent<EnemyPlane>();
        //10% chance of adding a dialogue for "plane"
        FindObjectOfType<DialogueManager>().CreateRandomSpawnEnemyText(go, plane._name, 10);
```

### CreateEnemyText(GameObject target, string EnemyPlaneName, int dialogueIndex)
Produces a text bubble attached to target. The function will search for dialogue options for "enemy" and pick the dialogue at dialogueIndex

Input parameters:
* GameObject target : The GameObject that you Instantiated.
* string EnemyPlaneName: EnemyPlane._name.
* int dialogueIndex: Chosen dialogue in EnemyDialogues array in AudioManager.cs

Example Usage:

``` csharp
    GameObject go = GameObject.Find("EnemyPlane0(Clone)");
    // Have my BF109E enemy say "Die"
    FindObjectOfType<DialogueManager>().CreateEnemyText(GameObject go, BF109E, 0);
```
