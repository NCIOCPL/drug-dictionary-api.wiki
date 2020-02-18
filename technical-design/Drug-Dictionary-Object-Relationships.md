# Drug Dictionary Object Relationships

[[/images/diagrams/drug-dictionary.png|Object Relationships]]

The `DrugAlias` type is used in "Expand" and "Autocomplete" searches in order to include the preferred name for a drug when an alias appears in the list.  e.g. When expanding 'G', the name "Gadavist" (an alias) will be accompanied by the text "(Other name for gadobutrol)".  So an instance of `DrugAlias` will contain the alias value in its `Name` property (Gadavist) and the `PreferredName` will have the canonical name (gadobutrol).