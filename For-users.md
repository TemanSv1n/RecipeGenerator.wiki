This program allows you to easily generate **Create.Mc** crafting recipes. Also some vanilla (furnaces) recipes are available.

**Explanation**

![recipeGen_описание](https://github.com/TemanSv1n/RecipeGenerator/assets/125282046/f43cbdb6-0baf-4b5a-9b4a-d88061bd2163)

To start creating your recipe press "Load recipe template". Then enter your recipe's id. (e.g. "create:milling"). If you all right, there will appear recipe template. 

Before adding components to the recipe you should know something about the program itself...

The program consists of 3 objects:
* TextField - Display of the text, that can be edited
* System Dictionary - Py. Dictionary that is used in the code
* System JSON - JSON file used for text indent formatting and saving data

By default synchronization is going automatically. But when you are editing TextField, no one except you will sync that. So you need to press the arrow-up button for that. It will sync all objects. **You won't need arrow-down and circular-arrows buttons**! They are D.E.B.U.G.

Now you are ready to add components...

Or not?

There is a star-button for adding components. But it won't work without **Item Entry Params**

Learn them one by one:
* Ingredient-Result --- is responsible for the input type of component. (e.g. we put cobblestone in the furnace as ingredient to get stone as result)
* Item-Fluid --- is responsible for the _aggregation state_ of component. (e.g. item = minecraft:bread, fluid = minecraft:lava)
* Name-Tag --- is responsible for the naming type (e.g. name = minecraft:bread, tag = forge:milk)
* Basic-Potion --- special fluid-only parameter. It turns your fluid into "create:potion" with given effect name.
* Quantity --- quantity of the component. In items there is "count", in fluid "amount"
* Chance --- return chance of the component. You should write it in Java double format, where 1 = 100% (e.g. chance = 0.97 --- return chance is 97%)
* Identificator --- ID of your component. Should be in minecraft ID format. (e.g. id = minecraft:bread)

Also you should know that if an Entry Param is grayed out, you can't use it. It can be caused by recipe's limitation (e.g. minecraft:smelting doesn't support fluids) or incompatibility of params (e.g. Item param does not support Potion param). Even both are available!

Where i should learn about that? Actually nowhere (i didn't found or probably wasn't searching). 

But there is official **Create** [repo](https://github.com/Creators-of-Create/Create/tree/mc1.18/dev/src/generated/resources/data/create/recipes). You can analyse the contents and understand recipes' limitations.

Also you can analyse the [**functions_scripts/gencore/json_data/recipes**](https://github.com/TemanSv1n/RecipeGenerator/tree/main/functions_scripts/gencore/json_data/recipes). Each .json file has got its limitations list (More details in **For devs** page [isn't ready yet]). 

But if you think that something isn't correct, you can manually change the file. Please report bugs in the **Issues** with _.json incorrect_ tag.

**Which recipe templates are available?**
Go into the [**functions_scripts/gencore/json_data/recipes**](https://github.com/TemanSv1n/RecipeGenerator/tree/main/functions_scripts/gencore/json_data/recipes) directory and check...


**How to save the file?**
There are 2 options:
1. Copy TextField's content and paste into an empty file
2. Copy **car.json** file from program's directory and paste it somewhere. Don't forget to rename)))


