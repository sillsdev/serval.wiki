The following are the coding guidelines for development for Serval (and for the NLP team in general).
* For setting up your development environment, please look at the [README](https://github.com/sillsdev/serval/blob/main/README.md).

# General guidelines

## Code formatting - CSharpier
All C# code should be formatted using [CSharpier](https://csharpier.com/). The best way to enable support for CSharpier is to install the appropriate [IDE extension](https://csharpier.com/docs/Editors) and configure it to format on save.

Try to resolve all spelling issues by adding new entries into the settings.json if necessary.
* These abbreviations are valid: https://github.com/abbrcode/abbreviations-in-code

## Coding conventions
[Here](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/identifier-names) is a good overview of naming conventions. [Here](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions) is a good overview of coding conventions. If you want to get in to even more detail, check out the [Framework design guidelines](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/) and the [ASP.NET Core Best Practices](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/best-practices?view=aspnetcore-9.0).

## No warnings on builds
The `.editorconfig` file specifies many of the naming conventions and formatting checks.  All of the warnings should be resolved.  Projects are set to fail if there are warnings on builds.

# Accumulated wisdom - fodder for code reviews

## Microservice decisions
* Don't access other component's models directly, but use MassTransit consumer/producers and contracts to pass messages between, say, Serval.DataFiles and Serval.Translation.

## Database updates
* If a new field has to be added to a model file (that is stored in a MongoDB) ask yourself:
  * If the field can legitimately be null in the future, make the field nullable
  * If the field cannot legitimately be null in the future, migrate the database 
