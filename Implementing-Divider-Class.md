# How To Implement A Divider Class

## Step 1 Enumeration:
The current types enum expects only a multiplier game mode. This will need to be changed to account for the different math problems needed in the game. 
**Change Types to MultiplierType**
You will then need to create a DividerType enum containing the different problem types to implement. With that, you will need to expand the TypeConverter to make a client-friendly ToString method for that type.
## Step 2 Divider  Class:
The class should ideally be static but it is not a requirement. For each DividerType create a method that holds the enums name with a get before it. If you wanted to implement `DividerType.TwoByThree` you would make a method like this: `public static Problem GetTwoByThree()`.
The Divider class should have it's own implementation of the multipliers `Dictionary<Types, Func<Problem>>` , `InitProblems`, `GetMethodByName`, and `Settings_SettingChanged`
- `Dictionary<Types, Func<Problem>>`: Holds a dictionary of divider types to the corresponding GetProblem method. And to call the method in the `Func` you use the `Invoke` Method
- `GetMethodByName`: Looks inside the targetted class for the given flags and finds any methods by name. You would need to change `typeof(Multiplier)` to `typeof(Divider)`
- `Settings_SettingChanged`: Is a needed event handler for when a setting is changed this will add or remove functions from the Function dictionary. This is needed so that the `GetRandomProblem` function is updated automatically

## Step 3 Settings:
There isn't really any absolute method of working with the settings classes or pages. **It is recommended to go through the linked classes provided**. The linked controls hook up to a given string in the `Settings` class so that the values of the control propagate throughout the application. The values of linked controls are saved as soon as they are written and do not need many external controls to operate.
For problem, types use the `GetProperty` and `SetProperty` methods. These will create the string in the dictionary for you and cast to the type you want, do not change types after creation. For app settings, you should add a new property to the Settings class with the given type. I used `nameof(MaxProblems)` so that I wouldn't have to think about the string name.

## Step 4 GameController:
This Is a big mess, It's the brain of the app and decides when to call to the database and listens for events from the pages. Most of the functions, events, and properties are set up independent of the multiplier class. You shouldn't have to change much here, but you will probably have to update the problemspage.xaml to be independent of the multiplier problems.

## Step 5 Database:
For whatever reason, there isn't a cross-platform manual query friendly implementation of SQLite databases for xamarin. SQLite is a serverless Structured Query Language(SQL). The current implementations are Object-Relational Mapping(ORM). What that means is that for every query you do you must have a corresponding class that follows the columns that the query returns. I did my best to avoid having to use this, but that's an uphill battle.
To implement Dividers into the database you would have to add a new column into the records table for data type. 0 for multiplication, 1 for the division. You would then need to also update the `InitializeAsync`method and `Problem` class to include the new columns. You would also need to change the LeftHand and RightHand data types from int to decimal to account for decimal points. You wouldn't want to use doubles as they are prone to float precision loss. For the GetProblemHistory if you choose to keep the GameController.History dictionary then you would need a dictionary of datatypes to a dictionary of keys to a list of problems. GameController.History isn't implemented in any way so it's optional to keep this functionality.
