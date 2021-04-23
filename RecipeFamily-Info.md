When Adding a Recipe there is a few things to note! 

# RecipeFamily
RecipeFamily Is Used for the Parent Recipe

# Recipe
Recipe Is Use for the Child Recipe Usually known as a Recipe Variant

# RequiresSkill
The Requires Skill Attribute Tells the game that this recipe needs to be crafted by someone with this Specific skill at this specific level

This also requires it to be an Int not a Float! and this is important because you can't use half a level in a Skill Reference because eco does not track that.

`[RequiresSkill(typeof(Skill), int)]`

# IngredientElement[]
IngredientElement is an Array Of Items that are required to Make the item

# Adding A New Ingredient
When adding an Ingredient Element there are a few ways to do this and a few things to note:

## Using a Specific Item
This requires the Item's Class Name and an Int ( whole number ) of how many to add

For a List OF All Item Names Check: Here

`new IngredientElement(typeof(Item), int);`

## Forcing a Static Cost ( Will always be this amount regardless of skills and modules)
This requires the Items Class Name, an Int ( whole number ) and a bool ( true/false )
True Means this recipe is static and the values should not change

`new IngredientElement(typeof(Item), int, true);`

## Using Skill Modifiers
Skill Modifiers will allow the recipe costs to be adjusted based on skill levels
This requires the Item Class Name, an int ( whole number) and a skill reference

`new IngredientElement(typeof(Item), int, typeof(Skill));`

## Using Talent Modifiers
Talent Modifiers allow the use of talents to adjust the costs ( only works with talents that have the Lavish Resource talent )
This requires the Item Class Name, an int ( whole number), a skill reference and a talent reference

`new IngredientElement(typeof(Item), int, typeof(Skill), typeof(Talent));`

## Using an Item Tag
The item Tag is a reference to a group of items under a single name
Tags are a string and must match the current tags in game

`new IngredientElement("Tag", int);`

# CraftingElement<T>
Crafting Element is the Type of item that should be given, 
The crafting element requires the Type to exist before it can be given, but be sure when writing your code you seperate the classes based on what they are, More info on Correct Code Etiquette for eco: here.

`new CraftingElement<Item>()`

Crafting Element also allows you to specify how many of this item to give for each instance of this recipe you can do so by adding a number in the ()

`new CraftingElement<Item>(int)`

If you leave it blank/empty it will default too 1

You can also not return a tag with the CraftingElement

IE Doing this will not work:

new CraftingElement<"Wood">()

# Experience On Craft
Experience on Craft is an int value ( whole number ) and you should only ever set this too 1 as this is affected by the house and food point combination

So when you set the Experience to 1 it is then times by the Total Value Points

1 * 80 ( 50 Food Points and 30 House Points) = 80

But if you set it too 2

2 * 80 ( 50 Food Points and 30 House Points) = 160

This should only be changed if you have a new skill that only has a few items and you need a better way for them too level up their skill 

# Labor In Calories

Labor In Calories is how many calories it should use to perform 1 unit of labor, this can then be affected by skill modifiers later on 

You can also set this to require a specific skill to put the labor into the work order

Basically, Labor In Calories: 250 Calories required to do 1 unit of labor ( or 1 recipe order )

Labor In Calories also requires an Int not a float.

`this.LaborInCalories = CreateLaborInCaloriesValue(250);`

Then to add a required skill you can do this:

`this.LaborInCalories = CreateLaborInCaloriesValue(250, typeof(Skill));`

# Craft Minutes
Craft Minutes is how long this should take to craft in minutes, 
This can use either a float or an int allowing for more precise times, 

Example: 5 = 5 Minutes but 5.5f = 5 Minutes and 30 Seconds

CraftMinutes can also be affected by Talents and Skills, The Talents that can be used to affect this timer are the ParallelSpeedTalent and the FocusedSpeedTalent

Here are the Different ways you can use this:

This is how you can Set just a time value that shouldn't be affected by modules or skills:

`this.CraftMinutes = CreateCraftTimeValue(1);` 

This is how you can Set a Timer Adjustment Based on a skill:

`this.CraftMinutes = CreateCraftTimeValue(typeof(Recipe), 1, typeof(Skill));`

This is how you can set a timer adjustment based on talents and skill values

`this.CraftMinutes = CreateCraftTimeValue(typeof(CoffeeCupRecipe), 1, typeof(PaperMillingSkill), typeof(PaperMillingParallelSpeedTalent), typeof(PaperMillingFocusedSpeedTalent));`

# Initialize Your Recipe
When you initialize your recipe you need to give it a display name and tell it what recipe we are attaching it too, here's how to do it:

This requires a Localizer.Do() or a Localizer.DoStr() these are apart of Eco's Localization for translating to another language ( its not automatic you need to supply translation files)

`this.Initialize(Localizer.DoStr("Display Name"), typeof(Recipe));`

# CraftingComponent
The Crafting Component is how we attach our recipe to a Crafting Table, 

It is important to remember that we can only Attach the Recipe to the Object not the Item otherwise your recipe will not work

For a Full List of all Vanilla Crafting Tables you can use, check: Here

`CraftingComponent.AddRecipe(typeof(TableObject), this);`

# A Simple Recipe
This is a simple recipe and an example on how it all pieces together:

```cs
    [RequiresSkill(typeof(PaperMillingSkill), 1)]
    public partial class CoffeeCupRecipe : RecipeFamily
    {
        public CoffeeCupRecipe()
        {
            this.Recipes = new List<Recipe>
            {
                new Recipe(
                    "Coffee Cup",
                    Localizer.DoStr("Coffee Cup"),
                    new IngredientElement[]
                    {
                        new IngredientElement(typeof(PaperItem), 5, typeof(PaperMillingSkill))
                    },
                    new CraftingElement<CoffeeCupItem>()
                    )
            };
            this.ExperienceOnCraft = 1;
            this.LaborInCalories = CreateLaborInCaloriesValue(250, typeof(PaperMillingSkill));
            this.CraftMinutes = CreateCraftTimeValue(typeof(CoffeeCupRecipe), 1, typeof(PaperMillingSkill), typeof(PaperMillingParallelSpeedTalent), typeof(PaperMillingFocusedSpeedTalent));
            this.Initialize(Localizer.DoStr("Coffee Cup"), typeof(CoffeeCupRecipe));
            CraftingComponent.AddRecipe(typeof(TailoringTableObject), this);
        }
    }
```
