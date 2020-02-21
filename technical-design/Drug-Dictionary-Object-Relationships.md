# Drug Dictionary Object Relationships

[[/images/diagrams/drug-dictionary.png|Object Relationships]]

### IDrugResource

Interface defining the common elements of a resource within the Drug Dictionary Elasticsearch/API. This covers the full terms as well as aliases because the user interface mixes the display of these two different things. (e.g. Expand shows the definitions of Full Terms, but also US Brand Names with a note that it is another name for the Generic name. Both link to the full definition) In order for Elasticsearch to support our use cases we need to **denormalize the data**.


In the tables below, the SOURCE defines the source in a Term document, which contains a `Term` element, using pseudo XPATH selectors.
* DrugTerm resources represent the `/Term` element itself.
* DrugAlias records are generated for EACH `/Term/OtherName` element within the Term document
The following conventions 
* `/Term/XXX` "selector" means the value should be the same for both the DrugTerm and DrugAlias records of that Term. 
* `./OtherName/XXX` "selector" refers the the elements of that specific DrugAlias.

>**_Indexing note:_** The Elasticsearch ID (`_id`) should be `TermId` in the case of a DrugTerm, and in the case of the DrugAliase, `TermId_<NUMBER>`, where NUMBER is some unique number within the collection of aliases for the DrugTerm. (The position of the alias in the array of aliases would be a good solution...)

| Field Name    | Type          | Description                   |
| ------------- | ------------- | ----------------------------- |
| TermId        | long          | The CDR ID of the full term for a DrugTerm, or the full term this alias represents <br><br> **SOURCE:** `/Term/@id` - Strip leading "CDR0*" and convert to long |
| Name          | string        | The name of this resource as it should be displayed on the listing pages <br><br> **SOURCE:** `/Term/PreferredName` for DrugTerm and `./OtherName/OtherTermName` for DrugAlias |
| FirstLetter   | char          | The first letter of the term as would be used by the expand endpoint <br><br> **SOURCE:** The first letter (a-z) of the value used for Name, or `#` if it is not a letter |
| Type      | DrugResourceType  | The type of this resource. <br><br> **SOURCE:** `DrugTerm` if DrugTerm, or `DrugAlias` if DrugAlias |
| TermNameType  | TermNameType  | The type of name for this resource. <br><br> **SOURCE:** `PreferredName` for DrugTerm; `./OtherName/OtherNameType` with spaces removed for DrugAlias. Acceptable values can be seen above in the TermNameType enumeration. |
| PrettyUrlName | string        | The url fragment used in the full defintion URL of `/def/<PrettyUrlName>`. <br><br> **SOURCE:** `/Term/CGovInfo/NCITName` processed using [Pretty Url Generation Rules](#pretty-url-generation-rules) |

### DrugTerm
An actual drug definition and what should be displayed on a View Definition page. **Implements all the properties of IDrugResource.**
| Field Name          | Type                | Description                   |
| ------------------- | ------------------- | ----------------------------- |
| Aliases             | TermAlias[]         | An array of the aliases (synonyms) for this term <br><br> **SOURCE:** A separate record for each `/Term/OtherName` element mapping to: <ul><li> Alias.Type - `./OtherName/OtherNameType` with spaces removed. Acceptable values can be seen above in the TermNameType enumeration. <li> Alias.Name - `./OtherName/OtherTermName`</ul>|
| Definition          | Definition          | The definition of the term. <br><br/> **SOURCE:** <ul><li>Definition.Html - `/Term/Definition/DefinitionText` transformed to HTML following the rules defined in [HTML Generation Rules](#html-generation-rules) <li> Definition.Text - `/Term/Definition/DefinitionText` with markup stripped </ul>|
| DrugInfoSummaryLink | DrugInfoSummaryLink | The patient information link for the drug, if it exists. <br><br> **SOURCE:** <ul><li>DrugInfoSummaryLink.Text - `/Term/CGovInfo/DISTitle` <li>DrugInfoSummaryLink.Url - `/Term/CGovInfo/DISUrl`  </ul>|
| NCIConceptId        | string              | The NCI Thesarus concept code for this term. <br><br> **SOURCE:** `/Term/@NCIThesaurusConceptID` |
| NCIConceptName      | string              | The NCI Thesarus concpet name for this term <br><br> **SOURCE:** `/Term/CGovInfo/NCITName` |

### DrugAlias
This is not a full term record, but just an alias for a full term and is used in "Expand" and "Autocomplete" searches in order to include the preferred name for a drug when an alias appears in the list.  e.g. When expanding 'G', the name "Gadavist" (an alias) will be accompanied by the text "(Other name for gadobutrol)".  So an instance of `DrugAlias` will contain the alias value in its `Name` property (Gadavist) and the `PreferredName` will have the canonical name (gadobutrol). **Implements all the properties of IDrugResource.**

| Field Name    | Type          | Description                   |
| ------------- | ------------- | ----------------------------- |
| PreferredName | string        | The name of the full term that this alias represents. (Used to display Other name for...)  <br><br> **SOURCE:** `/Term/PreferredName`    |

## HTML Generation Rules
Currently only:
* ExternalRef element gets marked up as a link (<a href=….) 

## Pretty Url Generation Rules
Bryan's code is used for the creation of the pretty_url_name and can be found here:
https://github.com/NCIOCPL/wcms-cts-term-map-gen/blob/master/pdq_index.js#L44