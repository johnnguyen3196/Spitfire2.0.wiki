# Gun Upgrades
| Name     | ID | Cost | Icon                                                     | Description                                  | Script |
|:--------:|:--:|:----:|:--------------------------------------------------------:|:--------------------------------------------:|:------:|
|DisableGun| 0  | 0 |![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Sprites/Empty.png)| Your guns will not shoot| [PlayerAttack.cs](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Scripts/Weapons/PlayerAttack.cs)
|DoubleShot| 1  | 0 |![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Sprites/DoubleShotSprite.png)|Fire 2 bullets at a time| [DoubleShot.cs](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Scripts/Weapons/GunAttacks/DoubleShot.cs)
|TripleShot| 2  | 1000 |![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Sprites/TripleShotSprite.png)|Fire 3 bullets at a time| [TripleShot.cs](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Scripts/Weapons/GunAttacks/TripleShot.cs)
|QuadShot  | 3  | 1500 |![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Sprites/QuadShotSprite.png)|Fire 4 bullets at a time| [QuadShot.cs](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Scripts/Weapons/GunAttacks/QuadShot.cs)
|UpgradeTripleShot| 4 | 2000 |![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Sprites/UpgradeTripleShotSprite.png)|Fire 3 bullets at a time. Center bullet does increased damage| [UpgradedTripleShot.cs](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Scripts/Weapons/GunAttacks/UpgradedTripleShot.cs)
|AutoCannon| 5  | 2000 |![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Sprites/AutoCannonSprite.png)| Fires 5 bullets per second| [AutoCannon.cs](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Scripts/Weapons/GunAttacks/AutoCannon.cs)
|HighVelocityShot| 6 | 2000 |![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Sprites/HighVelocityShotSprite.png)| Fires 1 high velocity bullet that does TONS OF DAMAGE|[HighVelocityShot.cs](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Scripts/Weapons/GunAttacks/HighVelocityShot.cs)
|UpgradeDoubleShot| 7 | 3000 | ![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Sprites/UpgradeDoubleShot.png)|Fires 2 bullets at a time with increased damage | [UpgradedDoubleShot.cs](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Scripts/Weapons/GunAttacks/UpgradedDoubleShot.cs)
|DoubleAutoCannon| 8 | 3000 | ![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Sprites/DoubleAutoCannonSprite.png)|Fires 10 bullets per second|[DoubleAutoCannon.cs](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Scripts/Weapons/GunAttacks/DoubleAutoCannon.cs)
|SmartHighVelocityShot| 9 | 3000 | ![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Sprites/SmartHighVelocityShotSprite.png)| Fires 1 high velocity bullet that does TONS OF DAMAGE. Bullet moves towards mouse direction upon firing | [SmartHighVelocityShot.cs](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Scripts/Weapons/GunAttacks/SmartHighVelocityShot.cs)
|Shotgun| 10| 0 | ![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Sprites/ShotgunSprite.png)| Shoot 3 bullets in a small spread|[Shotgun.cs](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Scripts/Weapons/GunAttacks/Shotgun.cs)

## Gun Tech Tree
![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Screenshots/TutorialPictures/TechTrees/GunTree.png)

# Missile Upgrades

| Name     | ID | Cost | Icon                                                     | Description                                  | Script |
|:--------:|:--:|:----:|:--------------------------------------------------------:|:--------------------------------------------:|:------:|
|DisableMissile| 0  | 0 |![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Sprites/Empty.png)| Your missiles will not shoot| [PlayerAttack.cs](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Scripts/Weapons/PlayerAttack.cs)
|SingleMissile| 1  | 0 |![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Sprites/SingleMissileSprite.png)|Fire 1 missiles at a time| [SingleMissile.cs](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Scripts/Weapons/MissileAttacks/SingleMissile.cs)
|DoubleMissile| 2  | 1000 |![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Sprites/DoubleMissileSprite.png)|Fire 2 missiles at a time| [DoubleMissile.cs](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Scripts/Weapons/MissileAttacks/DoubleMissile.cs)
|TripleMissile| 3  | 1500 |![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Sprites/TripleMissileSprite.png)|Fire 3 missiles at a time| [TripleMissile.cs](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Scripts/Weapons/MissileAttacks/TripleMissile.cs)
|SwarmerMissile| 4 | 2000 |![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Sprites/SwarmerMissileSprite.png)|Fire 8 swarmer missiles at a time. Swarmer missiles do half damage of regular missiles| [SwarmerMissile.cs](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Scripts/Weapons/MissileAttacks/SwarmerMissile.cs)
|PoisonMissile| 5  | 2000 |![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Sprites/SlowMissileSprite.png)| Fires a poison missile. Poison missiles slows all enemies in an area and does damage over time| [SinglePoisonMissile.cs](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Scripts/Weapons/MissileAttacks/SinglePoisonMissile.cs)

## Missile Tree
![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Screenshots/TutorialPictures/TechTrees/MissileTree.png)

# Escort Tree

| Name     | Cost | Icon                                                     | Description                                  | Script |
|:--------:|:----:|:--------------------------------------------------------:|:--------------------------------------------:|:------:|
|DisableEscort| 0 |![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Sprites/Empty.png)| No escorts will fly around you| None
|Squadron1| 0 |![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Sprites/Escort1Sprite.png)|1 Escorts wil rotate around player| [Squadron.cs](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Scripts/Weapons/Escort/Squadron.cs)
|Squadron2| 1000 |![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Sprites/Escort2Sprite.png)|2 Escorts wil rotate around player| [Squadron.cs](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Scripts/Weapons/Escort/Squadron.cs)
|Squadron3| 1500 |![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Sprites/Escort3Sprite.png)|3 Escorts wil rotate around player| [Squadron.cs](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Scripts/Weapons/Escort/Squadron.cs)
|Squadron4| 2000 |![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Sprites/Escort4Sprite.png)|4 Escorts wil rotate around player| [Squadron.cs](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Scripts/Weapons/Escort/Squadron.cs)
|Sword1| 2000 |![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Sprites/Sword.png)| A sword will rotate and deal damage to enemies on-hit. The sword also has a 50% chance to destroy enemy projectiles.| [Sword.cs](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Scripts/Weapons/Escort/Sword.cs)
|Lancaster1| 2000 |![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Sprites/UILancaster.png)| A bomber escort will rotate around the player and shoot bombs. The bomb will explode if the player's mouse is below the bomb projectile.|[Lancaster.cs](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Assets/Scripts/Weapons/Escort/Lancaster.cs)

## Escort Tree
![](https://github.com/johnnguyen3196/Spitfire2.0/blob/master/Screenshots/TutorialPictures/TechTrees/EscortTree.png)
