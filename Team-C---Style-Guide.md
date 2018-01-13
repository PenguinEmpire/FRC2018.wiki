# Code Style

## Naming Conventions

### Variables

* All variables are to be camel case - start with lowercase, then capitalize the first letter of each word.

  - Example: `int camelCase;` 

* All enumerated values are to be pascal case - the first letter of every word is capitalized.
  
  - Example: `fieldPos = Center;`

* Words in variable names may be abbreviated unless it causes conflict with understanding its purpose.

  - Acceptable: `Spark left1` (Given that there is no other first left spark on the robot)

  - Acceptable: `Spark l1` (Using L and R for left and right is an acceptable abbreviation)

  - Acceptable: `FieldPosition fieldPos` (Pos is a good abbreviation for position)

  - Unacceptable: `FieldPosition fPos` (When the variable is by itself, it is unclear what 'f' stands for)

* Booleans are not to be named "is..."

  - Acceptable: `bool leftSwitch`

  - Unacceptable: `bool isSwitchLeft`

### Structures and Objects

* All structures and objects are to be named in pascal case.

  - Example: `class Robot`

  - Example: `enum FieldPosition`

### Functions 

* Functions are to be named in pascal case.

  - Example: `void TankDrive();`

