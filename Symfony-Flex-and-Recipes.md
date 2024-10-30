Gives aliases to composer for installing packages
works together with [symfony recipes](https://github.com/symfony/recipes/blob/flex/main/RECIPES.md)

It creates and scaffold files thanks to recipes. 
E.g. basic core of symfony comes from the package symfony/framework-bundle, that has a recipe for scaffolding the project

To see all recipes in repo, check `composer recipes`

they work via a manifest.json

Symfony Flex is a Composer plugin that adds aliases for common packages and supports recipes, which are sets of configuration and setup files that get added to your project when you install new packages.