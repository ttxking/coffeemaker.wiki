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