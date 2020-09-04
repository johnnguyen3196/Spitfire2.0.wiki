# Adding Gun and Missile Upgrades

* Create a sprite for the upgrade in the UI (Check other UI sprites to see how yours should look like).

## Creating a Prefab

1. Create a sprite for the upgrade in the UI using your favorite photo editor. (Check other UI sprites to see how yours should look like).

2. 
    1. Drag and drop your UI sprite into the Sprite folder.
    2. Navigate to the Prefab folder.
    3. Open the SpriteManager Prefab.
    4. Modify the size of the Sprites array in the inspector to add your UI Sprite.
    5. Name your sprite. Drag and drop your UI Sprite from the Sprite folder into the "Sprite" variable.

![alt text](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Screenshots/TutorialPictures/UpgradeTutorial/Tutorial2.png)

## Coding your Upgrade
3.  Navigate to the Scripts/Weapons folder. Depending on the upgrade you want to make, open either the GunAttack or MissileAttack folder. Right-click on the folder and select Create -> C# script. Rename your script and open it.

![alt text](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Screenshots/TutorialPictures/UpgradeTutorial/Tutorial3.png)

4. Replace the MonoBehaviour parent class with Player Attack. Delete the Start() and Update() functions.

``` csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Shotgun : PlayerAttack
{
    
}
```

5. Add a public GameObject variable that will hold the projectile that this upgrade will be using. In this case, my shotgun upgrade will be shooting a bullet. (Not sure how to use other projectiles? Check out other upgrade scripts as an example.)

``` csharp
public GameObject bulletPrefab;
```

6. Create a constructor for your upgrade. *** **IMPORTANT** *** Check the [wiki](https://github.com/johnnguyen3196/Spitfire2.0/wiki/Upgrades) to make sure you have a unique ID for your upgrade.

``` csharp
public Shotgun()
    {
        //The name of your UI Sprite from Step 2
        this.UISpriteName = "Shotgun";
        //Set the type of your Upgrade. Either Type.Gun or Type.Missile
        this.type = Type.Gun;
        //Unique id for this upgrade. Check the wiki for a list of upgrades to make sure this id is unique.
        this.id = 10;
        //Load the PlayerBullet Prefab from the Resources folder. Check other upgrades as an example to see how you can use different projectiles
        bulletPrefab = Resources.Load("PlayerBulletObject") as GameObject;
    }
```

7. Override the Attack() function from the PlayerAttack() class. This function executes everytime the Player decides to attack with this Upgrade. Fix any compiling errors when finished.
``` csharp
public override void Attack(Transform transform)
    {
        //Shoot 3 bullets in a 6 degree arc
        float angle = (87.0f / 180.0f) * Mathf.PI;
        float offset = (3.0f / 180.0f) * Mathf.PI;

        for(int i = 0; i < 3; i++)
        {
            //Instantiate the PlayerBullet a little bit ahead of Player
            GameObject go = GameObject.Instantiate(bulletPrefab, new Vector3(transform.position.x, transform.position.y + 0.4f, transform.position.z), Quaternion.identity);
            //Get the instantiate PlayerBullet class from GameObject
            PlayerBullet bullet = go.GetComponent<PlayerBullet>();
            //Set the direction the bullet will travel in
            bullet.targetVector = new Vector3(Mathf.Cos(angle), Mathf.Sin(angle), 0);
            //Set the damage of the bullet
            bullet.damage = 10;
            //Set the speed of the bullet
            bullet.speed = 200;
            angle += offset;
        }
    }
```

## Adding your upgrade to the Upgrade menu

8. 
    1. Open the Upgrade scene from the Scene folder. 
    2. Select either the GunTree or MissileTree from the file hierarchy under Canvas and make sure it is set active (The checkmark next to the name of the tree in the inspector).
    3. Select any of the Upgrade toggles and duplicate it.
    4. Duplicate an arrow and move the toggle and arrow to desired position

![alt text](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Screenshots/TutorialPictures/UpgradeTutorial/Tutorial4.png)

9. 
    1. Rename the duplicated toggle
    2. Set the text through the Inspector of the toggle through "ToggleName"Text
    3. Set the background Sprite through Inspector of the toggle by selecting Background and changing the Source Image to your UI Sprite

![alt text](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Screenshots/TutorialPictures/UpgradeTutorial/Tutorial5.png)

10. Select the Canvas GameObject and open either the GunTree or MissileTree array in the inspector. Modify the array to add your upgrade. Rename the upgrade and modify the "PowerUp" variable to the "this.id" variable from Step 6.

11. If your upgrade leads to other upgrades, modify the Children array. Modify the size of the array and add the name of the Upgrade you want to lead to.

12. Modify Children array of the previous upgrade. In my case, TripleShot leads to Shotgun, so I add Shotgun to the the Children array in TripleShot.

![alt text](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Screenshots/TutorialPictures/UpgradeTutorial/Tutorial6.png)

## Finishing touches

13. Navigate through Scripts/UI and open the UpgradeMenu.cs script. Open the script and scroll to the bottom of the Tree Button region. Copy one of the previous functions and change the line where I put comments.

``` csharp
public void ShotgunSelect()
    {
        // Make sure that the integer in the next 3 lines are not used in other functions and are the same in this function and are unique from other functions(In this case, 23 since no other function uses this). Failure to do this will cause weird Toggle issues
        toggles[23] = toggles[23] ? false : true;
        SetAllSelectToFalse(23);
        if (toggles[23])
        {
            //Instantiate the class that you made in Step 6
            weaponSelect = new Shotgun();
            Info.SetActive(true);
            // Set the name of your upgrade
            Info.transform.GetChild(1).GetComponent<TextMeshProUGUI>().text = "Shotgun";
            // Set the description of your upgrade
            Info.transform.GetChild(2).GetComponent<TextMeshProUGUI>().text = "Shoot 3 bullets in a small spread";
            // Find your UI Sprite from the SpriteManager by name from Step 2
            Info.transform.GetChild(3).GetComponent<Image>().sprite = FindObjectOfType<UISpriteManager>().Find("Shotgun");
            // Set the cost text of your upgrade
            Info.transform.GetChild(4).GetComponent<TextMeshProUGUI>().text = "Cost: 0";
            // Set the Name of your upgrade. **Important** make sure it is the same as your Toggle name
            powerupName = "Shotgun";
        }
        else
        {
            escortSelected = false;
            Info.SetActive(false);
        }
        //The next two numbers will be the cost of your upgrade in points
        DisableUpgradeButton(0);
        upgradeCost = 0;
        DisableEquippedButton(data);
    }
```

14. Open your Toggle in the file hierarchy and set the On Value Change function to the function you just wrote in Step 14.

![alt text](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Screenshots/TutorialPictures/UpgradeTutorial/Tutorial7.png)

15. Navigate to Scripts/Managers and open the WeaponManager.cs script. In either FindGun() or FindMissile a switch case using the unique ID from Step 6 and 10. This switch case will instantiate your upgrade class from Step 6.

``` csharp
public PlayerAttack FindGun(int gun)
    {
        switch (gun)
        {
            // Unique ID of your upgrade
            case 10:
                // Instantiate your upgrade class and return it
                return new Shotgun();
            default:
                return new PlayerAttack();
        }
    }
```

16. Test your upgrade! If you have any problems, submit a Github issue.

![alt text](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Screenshots/TutorialPictures/UpgradeTutorial/Tutorial8.png)