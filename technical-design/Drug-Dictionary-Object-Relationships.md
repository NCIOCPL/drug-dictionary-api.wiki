# Drug Dictionary Object Relationships

[[/images/diagrams/drug-dictionary.png|Object Relationships]]

The `DrugAlias` type is used in "Expand" and "Autocomplete" searches in order to include the preferred name for a drug when an alias appears in the list.  e.g. When expanding 'G', the name "Gadavist" (an alias) will be accompanied by the text "(Other name for gadobutrol)".  So an instance of `DrugAlias` will contain the alias value in its `Name` property (Gadavist) and the `PreferredName` will have the canonical name (gadobutrol).

### IDrugResource

Interface defining the common elements of a resource within the Drug Dictionary Elasticsearch/API. This covers the full terms as well as aliases because the user interface mixes the display of these two different things. (e.g. Expand shows the definitions of Full Terms, but also US Brand Names with a note that it is another name for the Generic name. Both link to the full definition)

| Field Name    | Type          | Description                   |
| ------------- | ------------- | ----------------------------- |
| TermId        | long          | The CDR ID of the full term for a DrugTerm, or the full term this alias represents |
| Name          | string        | The name of this resource as it should be displayed on the listing pages |
| FirstLetter   | char          | The first letter of the term as would be used by the expand endpoint |
| TermType      | DrugTermType  | The type of this resource, a FullTerm if DrugTerm, or Alias if DrugAlias |
| TermNameType  | TermNameType  | The alias (synonym) type of the DrugAlias, or PreferredName if a DrugTerm |

### DrugTerm
An actual drug definition and what should be displayed on a View Definition page. **Implements all the properties of IDrugResource.**
| Field Name          | Type                | Description                   |
| ------------------- | ------------------- | ----------------------------- |
| PrettyUrlName       | string              | The url fragment used in the full defintion URL of `/def/<PrettyUrlName>` <TODO LINK TO RULES HERE> |
| Aliases             | TermAlias[]         | An array of the aliases (synonyms) for this term |
| Definition          | Definition          | The definition of the term |
| DrugInfoSummaryLink | DrugInfoSummaryLink | The patient information link for the drug, if it exists |
| NCIConceptId        | string              | The NCI Thesarus concept code for this term |
| NCIConceptName      | string              | The NCI Thesarus concpet name for this term |

### DrugAlias
This is not a full term record, but just an alias for a full term. **Implements all the properties of IDrugResource.**
| Field Name    | Type          | Description                   |
| ------------- | ------------- | ----------------------------- |
| PreferredName | string        | The name of the full term that this alias represents. (Used to display Other name for...)      |

>**_Indexing note:_** The Elasticsearch ID (`_id`) should be `TermId` in the case of a DrugTerm, and in the case of the DrugAliase, `TermId_<NUMBER>`, where NUMBER is some unique number within the collection of aliases for the DrugTerm. (The position of the alias in the array of aliases would be a good solution...)


