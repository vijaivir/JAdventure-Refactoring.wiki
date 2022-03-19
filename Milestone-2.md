## Introduction

Our initial [project](https://github.com/realjaidhaliwal/game-of-life-modern-java) for Milestone 1 was comparatively small and we were unable to recognize sufficient code smells and refactoring opportunities. After exploring several projects, we decided to work on JAdventure, a text-based Role Playing Game (RPG) written in Java. We chose this project as we were able to identify a variety of code smells and it had a greater unit test coverage.  

## Code Smells
describe the identified code smells and how you identified them

The IntelliJ Deodorant plugin, SonarLint plugin, and manual inspections were used to identify the following code smells:

### Bloaters
Long methods, large classes, long parameter lists, or not creating small classes for small objects cause the code to "bloat." This is the most common code smell as developers build on top of their existing code and add new functionality, adding complexity to the code and making it difficult for another person to understand the code. Bloaters can be refactored by extracting some functionality or redundant code into a new method.

- Long Methods
	- `equipItem` method in `Entity` class
		- Identified using IntelliJ's SonarLint plugin
		- The `equipItem` method was identified to have a cognitive complexity of 22 which is above SonarLint's recommended amount of 15.
		- Long methods make code harder to maintain and decrease the readability of code. 
	- `startConversation` method in `ConversationManager` class
		- Identified using IntelliJ's Deodorant plugin
	- `checkForCharacterChange` method in `Player` class
		- Identified using IntelliJ's Deodorant plugin
### Couplers
Feature envy, message chain, and middleman classes are some examples of couplers. One code smell we identified was Feature Envy which occurs when a method accesses data from another object more than its own data. It can be corrected by moving a method into a more appropriate class or extracting the method by splitting it into more relevant classes. Another smell we identified was Inappropriate Intimacy. A classes methods served only to modify the fields of another class.

- Feature Envy
	-  `attack` method in `BattleMenu` class
		- Identified using IntelliJ's IntelliJDeodorant plugin
		- The `attack` method was identified as having 7 data accesses to the `Entity` class and only 1 to `BattleMenu`. The one to `BattleMenu` was just to a `Random` import and so isn't a true access of the class.
	- `equip`, `unequip`, and `viewStats` method in `BattleMenu` class
		- Identified using IntelliJ's IntelliJDeodorant plugin
		- These methods were identified because they only used data from the `Player` class. 
- Inappropriate Intimacy
	-  Merged `CharacterChange` class into Player
		- Identified using IntelliJ's IntelliJDeodorant plugin
		- This class only serves the functionality to update a `Player`'s status when they kill something. As this functionality is part of the `Player` it makes sense to move it to the class.

## Testing Code
describe the coverage of the impacted code and any tests that you needed to add

The coverage of the unit tests that were were typically between 70-100% of lines/class. Most of our refactoring were done in classes with high coverage, however, tests were added to increase the coverage as needed.

<img width="501" alt="Screen Shot 2022-03-18 at 5 39 37 PM" src="https://user-images.githubusercontent.com/70666840/159099887-177f2098-c35a-4476-a0dc-3e47c032eef5.png">

### Tests added
#### `testEquipItem_ItemAlreadyInLocation`
This test was added to increase coverage of the `Entity` class, specifically in the `equipItem` method. This test covered the case when an item is being equipped in a location that already has a item

#### `testPlayerAttacksGoblin` and `testGoblinAttacksPlayer`
These tests were added to the `Entity` class to test that the attack method triggers a health change in the receiving entity. Specifically, a player entity attacking a goblin entity and vice versa.

#### `playerTypeTest`
This test covers the functionality to update the `Player` type on kill that was previously in the `CharacterChange` class.

## Refactoring
describe the planned refactoring, describe which steps where performed and how (e.g., using the IDE). Use screen shots where appropriate. Describe an assessment of the merit of the result.  Demonstrate that the refactoring has not broken the software (run the unit tests)

### Refactoring 1: Long Method in `Entity` class
The planned refactoring:
1. Add test in `EntityTest` for the case when an item is being equipped in a location that already has a item
2. Use IntelliJ's built in refactoring tools to extract a method from lines 193-211 of `Entity` class
3. Rerun test to ensure that functionality did not change due to refactoring

The `equipItem` prior to refactoring

<img width="1675" alt="Entity, long method 1" src="https://user-images.githubusercontent.com/70666840/159056468-05d7a24d-13a4-48af-aa2b-2a2f8862eb20.png">
<img width="1673" alt="Entity, long method 2" src="https://user-images.githubusercontent.com/70666840/159056480-097def82-4ed0-4646-9c7e-2fc7473a9f04.png">

Steps taken:
1. Increase coverage of unit tests in `equipItem` method
	- Added a test `testEquipItem_ItemAlreadyInLocation` in `EntityTest` to cover case when an item is being equipped in a location that already has a item
2. Use IntelliJ's built in refactoring tools to extract a method from lines 193-211 of `equipItem` method
	- By selecting the lines that you want extracted, we can right click then go Refract->Extract Method.
	- The automated tool made a `getEquipmentLocation` method that returned an `EquipmentLocation`

<img width="838" alt="Entity, extracting process" src="https://user-images.githubusercontent.com/70666840/159064548-88b34b90-f881-4d69-a708-82d13467050a.png">

3. Modify the auto-generated method 
	- With suggestion from team members, the new method was changed from `getEquipmentLocation` to `deequipEquipment`
	- The code that changed the place variable was removed from extracted method and placed back into `equipItem` function
	- Return value `deequipEquipment` was changed to void as the place variable is not changed anymore
	- These changes further increased the readability of the code as developers won't need to read through the `deequipEquipment` method to see how the place variable is changed. 

The `equipItem` after to refactoring:

<img width="1601" alt="entity, changed equipitem" src="https://user-images.githubusercontent.com/70666840/159058026-15647128-ae19-4030-89c6-37814b05ef94.png">

New `deequipEquipment` method:

<img width="921" alt="entity, modified extracted method" src="https://user-images.githubusercontent.com/70666840/159058038-0b85329c-3931-496f-ad51-8cf421e4e4bc.png">

SonarLint does not show code smell for cognitive complexity for this method anymore. 

<img width="1138" alt="entity SonarLint after" src="https://user-images.githubusercontent.com/70666840/159058089-dd99377d-2c2f-4ead-bf5b-e5f14c03f447.png">

4. Rerun test to ensure that functionality did not change due to refactoring. Step one of the refactoring process ensured that all of the extracted lines of code were covered in unit test. The refactored code passed all tests. The tests were ran twice:
	- Running tests in the IDE
	<img width="1674" alt="entity, post tests" src="https://user-images.githubusercontent.com/70666840/159063584-c9cdcabe-63aa-4f5e-867b-4373cfeae0dc.png">

	- The CI running unit tests whenever a commit is made on pull request
	<img width="944" alt="Screen Shot 2022-03-18 at 11 39 15 AM" src="https://user-images.githubusercontent.com/70666840/159064055-efceaa8b-2875-47c1-9e75-af528c88a53b.png">

The passing tests confirm the unchanged functionality of the refracted code.

### Refactoring 2: Long Method in `ConversationManager`

The IntelliJ Deodorant Plugin identified a long method [`startConversation`](https://github.com/realjaidhaliwal/JAdventure-Refactoring/blob/76ba42f4d6000482cd081dc816b480d36810a05a/src/main/java/com/jadventure/game/conversation/ConversationManager.java#L112) in the `ConversationManager` class. The plan to refactor this method was to use Deodorants automatic refactor to create new `getLine` and `getLines` methods. 

The following screenshots show the method before and after the refactoring:

**Before:**

![](https://github.com/realjaidhaliwal/game-of-life-modern-java/blob/d7547626d91771967c37197abce0e7d0ef2129d7/screenshots/Screen%20Shot%202022-03-18%20at%208.40.34%20PM.png)

**After:**

![](https://github.com/realjaidhaliwal/game-of-life-modern-java/blob/d7547626d91771967c37197abce0e7d0ef2129d7/screenshots/Screen%20Shot%202022-03-18%20at%208.39.39%20PM.png)

Although this refactoring didn't enhance the software performance, it made the code more readable and easier to understand. After the refactoring was complete, all the unit tests still passed and it did not break the software.

![](https://github.com/realjaidhaliwal/game-of-life-modern-java/blob/d7547626d91771967c37197abce0e7d0ef2129d7/screenshots/Screen%20Shot%202022-03-18%20at%208.36.44%20PM.png)

### Refactoring 3: Long Method in `Player` class

The IntelliJ Deodorant Plugin also identified another long method [`checkForCharacterChange`](https://github.com/realjaidhaliwal/JAdventure-Refactoring/blob/76ba42f4d6000482cd081dc816b480d36810a05a/src/main/java/com/jadventure/game/entities/Player.java#L552) in the `Player` class. The plan to refactor this method was to use Deodorants automatic refactor to create a new `getString` method but after feedback from Owen the method was named more appropriately to `getHighestCharacter`. 

The following screenshots show the method before and after the refactoring:

**Before:**

![](https://github.com/realjaidhaliwal/game-of-life-modern-java/blob/d7547626d91771967c37197abce0e7d0ef2129d7/screenshots/Screen%20Shot%202022-03-18%20at%208.40.34%20PM.png)

**After:**

![](https://github.com/realjaidhaliwal/game-of-life-modern-java/blob/d7547626d91771967c37197abce0e7d0ef2129d7/screenshots/Screen%20Shot%202022-03-18%20at%208.32.34%20PM.png)

This refactoring also made the code more readable and easier to understand. After the refactoring was complete, all the unit tests still passed as shown by the execution of the JAdventure unit test workflow below:

![](https://github.com/realjaidhaliwal/game-of-life-modern-java/blob/d7547626d91771967c37197abce0e7d0ef2129d7/screenshots/Screen%20Shot%202022-03-18%20at%208.36.18%20PM.png)

### Refactoring 4: Feature Envy of the `Entity` class in `BattleMenu` class

#### The planned refactoring:

1. Add tests in `EntityTest` for the `attack` method
2. Use IntelliJ's built in refactoring tools to move the method from the `BattleMenu` class to the `Entity` class
3. Rerun test to ensure that functionality did not change due to refactoring

#### Steps taken:

##### 1. Add Tests
The `testPlayerAttacksGoblin` and `testGoblinAttacksPlayer` tests were added to the `Entity` class to test that the attack method triggers a health change in the receiving entity. Specifically, a player entity attacking a goblin entity and vice versa.

```Java
	@Test
    public void testPlayerAttacksGoblin() {
        Player player = Player.load("sewer_rat_test");
        Monster gobo = new Goblin(player.getLevel());
        // Guarantee damage
        gobo.setArmour(0);

        int initial_health = gobo.getHealth();
        player.attack(gobo);
        int final_health = gobo.getHealth();
        assertTrue("Failure - goblin did not take damage, this should be guaranteed", initial_health>final_health);
        assertTrue("Failure - health is negative", final_health>=0);
    }

    @Test
    public void testGoblinAttacksPlayer() {
        Player player = Player.load("sewer_rat_test");
        Monster gobo = new Goblin(player.getLevel());
        // Guarantee damage
        player.setArmour(0);

        int initial_health = player.getHealth();
        gobo.attack(player);
        int final_health = player.getHealth();
        assertTrue("Failure - goblin did not take damage, this should be guaranteed", initial_health>final_health);
        assertTrue("Failure - health is negative", final_health>=0);
    }
```

##### 2. Refactor
The automatic refactor was performed by IntelliJDeodorant. 

There were issues with this as the `Random` library was used through a parameter input of the `BattleMenu` class instead of importing the library into `Entity`. This was fixed manually.

Changed method name from `attack` to `startCombat` to better describe functionality and distinguish the method from the existing `attack` method in `Entity`.

##### 3. Testing
All tests passed.

```Bash
Results :




Tests run: 77, Failures: 0, Errors: 0, Skipped: 0

[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  5.079 s
[INFO] Finished at: 2022-03-18T04:04:55Z
[INFO] ------------------------------------------------------------------------
```

#### Assessment
The `attack` method was only used in the `BattleMenu` class, however, it is conceivable that its functionality could be used in other parts of the game in the future. Since, the method relies solely on the `Entity` class, it makes sense to move the method to a more general and accessible location.

### Refactoring 5: Feature Envy of the `Player` class in `BattleMenu` class

#### The planned refactoring:

1. Add tests for the `equip`, `unequip`, and `viewStats` methods
2. Use IntelliJ's built in refactoring tools to move the methods from the `BattleMenu` class to the `Player` class
3. Rerun test to ensure that functionality did not change due to refactoring

#### Steps taken:

##### 1. Add Tests
These methods utilize player input, so, rather than implementing functional testing I've will instead perform manual testing to confirm proper refactoring. Given the simplicity of these methods, I believe this is adequate.

##### 2. Refactor
The automatic refactor was performed by IntelliJDeodorant. 

Changed method names of `equip` and `unequip` to `promptEquip` and `promptUnequip` to better describe functionality and distinguish the methods from existing methods.

##### 3. Testing
All automated tests passed. Manual testing was successful.

```Bash
Results :




Tests run: 77, Failures: 0, Errors: 0, Skipped: 0

[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  8.018 s
[INFO] Finished at: 2022-03-18T05:38:36Z
[INFO] ------------------------------------------------------------------------
```

#### Assessment
The `equip`, `unequip`, and `viewStats` methods were only used in the `BattleMenu` class, however, it is conceivable that their functionality could be used in other parts of the game in the future. Since, the methods rely solely on the `Player` class, it makes sense to move them to a more general and accessible location.

### Refactoring 6: Merge the `CharacterChange` class into `Player` class

#### The planned refactoring:

1. Add tests for the methods of `CharacterChange`
2. Use IntelliJ's built in refactoring tools to move the methods from the `BattleMenu` class to the `Player` class
3. Rerun test to ensure that functionality did not change due to refactoring

#### Steps taken:

##### 1. Add Tests
Added a test case to check if a player's levels are adjusted properly when the functionality of `CharacterChange` is triggered.

```Java
	@Test
    public void playerTypeTest() {
        Player player = Player.load("sewer_rat_test");
        assertEquals("Failure - test player not properly loaded", "Sewer Rat", player.getCurrentCharacterType());
        player.trigger("kill", "Brotherhood Member");
        assertEquals("Failure - test player type did not change", "Syndicate Member", player.getCurrentCharacterType());
    }
```

##### 2. Refactor
The automatic refactor was performed by IntelliJDeodorant. The `trigger` and `checkForCharacterChange` methods were appended to the `Player` class.

##### 3. Testing
All automated tests passed.

```Bash
Results :




Tests run: 75, Failures: 0, Errors: 0, Skipped: 0

[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  7.872 s
[INFO] Finished at: 2022-03-18T01:16:45Z
[INFO] ------------------------------------------------------------------------
```

#### Assessment
This refactoring centralizes some of the of functionality of the `Player` class, however, it also increases the length of the `Player` class, an already large class. For these reasons the effectiveness of this refactoring is debatable. Personally, I would prefer to merge the classes if this were my own project.

## Team work log 
| Member(s) | Task                                                                         | Time Spent |
| --------- | ---------------------------------------------------------------------------- | ---------- |
| All       | Searched for new Java project.                                               | 45 mins    |
| Owen      | Reorganized wiki for Milestone 2                                             | 10 mins    |
| Owen      | Setup workflow to run tests                                                  | 20 mins    |
| Owen      | Refactored feature envy code smells and updated test coverage                | 6 hrs      |
| Karen     | Analyzed code for code smells                                                | 30 mins    |
| Karen     | Added unit tests and refactored Long Method in Entity Class                  | 1.5 hrs    |
| Owen      | Reviewed Long Method in Entity Class PR                                      | 15 mins    |
| Jai       | Code smell analysis and refactored long methods                              | 1 hr       |
| Jai       | Drafted Wiki Introduction and Code Smells section                            | 30 mins    |
| Owen      | Reviewed Jai's Refactoring Long Methods PR                                   | 20 mins    |
| Karen     | Added to code smells and refactoring sections of wiki                        | 45 mins    |
| Jai       | Added to Refactoring and Code Smells section of Wiki                         | 40 mins    |
| Owen      | Added to Refactoring and Code Smells section of Wiki and improved formatting | 1.75 hrs   |
