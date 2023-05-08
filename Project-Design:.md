The project has several folders where classes were grouped by affinity.

> Yes. There really are many classes, but the idea is to create classes with single responsibility based on good design practices.

## Parser:
> Responsible for importing files, environment settings, session logs and defining what data needs to be shown in the output.

## Parser.Core.Regex:
> Responsible for applying the patterns and parameters that will be extracted during the parser process.

## Parser.Core.Log:
> Responsible for defining the identity of each log and extracting the correct data parameters.

## Format:
> Responsible for formatting the output data, extracting information from the views created during the parser process.

## Group:
> Responsible for grouping data from views that need to be detailed.

## List:
> Responsible for management classes that need to be detailed.

## Model:
> Responsible for defining views structure and reusing information.

## View:
> Responsible for organizing views and grouping data by log types.

## Useful:
> Responsible for applying generic function and leaving the code as clean as possible.