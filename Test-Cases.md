List of test cases
| ID | Name                                         | Description                                                                           | Requirement ID |
|----|----------------------------------------------|---------------------------------------------------------------------------------------|----------------|
| 1  | testAddRecipe()                              | Test adding valid recipe                                                              |        2       |
| 2  | testAddDuplicateRecipe()                     | Test adding a duplicated recipe                                                       |        2       |
| 3  | testDeleteRecipe()                           | Test deleting a recipe                                                                |        3       |
| 4  | testDeleteNonExistRecipe()                   | Test deleting a recipe that doesn't exist                                             |        3       |
| 5  | testEditRecipe()                             | Test editing a recipe                                                                 |        4       |
| 6  | testEditNonExistRecipe()                     | Test editing a recipe that doesn't exist                                              |        4       |
| 7  | testAddInventory()                           | Test adding inventory into the coffee machine                                         |        5       |
| 8  | testAddInventoryException()                  | Test that the program return AddInventoryException when add with malformed quantities |        5       |
| 9  | testCheckInventory()                         | Test the inventory return the correct value                                           |        6       |
| 10 | testUpdateCoffeeInventory()                  | Test update coffee in the inventory                                                   |        6       |
| 11 | testUpdateMilkInventory()                    | Test update milk in the inventory                                                     |        6       |
| 12 | testUpdateSugarInventory()                   | Test update sugar in the inventory                                                    |        6       | 
| 13 | testUpdateChocolateInventory()               | Test update chocolate in the inventory                                                |        6       |     
| 14 | testPurchaseBeverage()                       | Test purchase beverage with valid input                                               |        7       |
| 15 | testPurchaseBeverageWithNotEnoughMoney()     | Test purchase beverage with  not enough money input                                   |        7       |
| 16 | testPurchaseBeverageWithNotEnoughInventory() | Test purchase beverage with not enough inventory stock                                |        7         |
| 17 | testPurchaseBeverageWithNonValidRecipe()     | Test purchase beverage with non valid recipe                                          |        7         |
| 18 | testSetChocolate()                           | Test settinh chocolate value in the inventory                                         |
|
| 19 | testAddChocolateWithNonInteger()             | Test adding chocolate with non integer value in the inventory                         |              |
| 20 | testAddChocolateWithNegativeInteger()        | Test adding chocolate with negative integer value in the inventory                    |              |
| 21 | testSetCoffee()                              | Test setting coffee value in the inventory                                            |
|
| 22 | testAddCoffeeWithNonInteger()                | Test adding coffee with non integer value in the inventory                            |              |
| 23 | testAddCoffeeWithNegativeInteger()           | Test adding cofee with negative integer value in the inventory                        |              |
| 24 | testSetMilk()                                | Test setting milk value in the inventory                                              |
|
| 25 | testAddMilkWithNonInteger()                  | Test adding milk with non integer value in the inventory                              |                |
| 26 | testAddMilkWithNegativeInteger()             | Test adding milk with negative integer value in the inventory                         |              |
| 27 | testSetSugar()                               | Test setting sugar value in the inventory                                             |
|
| 28 | testAddSugarWithNonInteger()                 | Test adding sugar with non integer value in the inventory                             |              |
| 29 | testAddSugarWithNegativeInteger()            | Test adding sugar with negative integer value in the inventory                        |              |
| 30 | testEnoughIngredients()                      | Test checking if the inventory have the ingredients for specific recipe               |              |