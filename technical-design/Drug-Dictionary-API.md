## Drug Dictionary Object Relationships

[[/images/diagrams/drug-dictionary.png|Object Relationships]]

More information on objects can be found at [Drug Dictionary Object Relationships](Drug-Dictionary-Object-Relationships)

### API Specific Types
Below are additional types that are only used in supporting the API methods.

#### MatchType
Enumeration containing either:
* Begins - Should we do a starts with search
* Contains - Should we do a contains search

#### Suggestion

#### DrugResourceResults

## API Methods
Below are the methods for this API

### Autosuggest
Used for Autocompletions.
* **Base URL:** `/Autosuggest`

#### GetSuggestions
Searches for dictionary terms with name matching the query text.
* **URL Pattern:** `{searchText:required}`
* **Return Type:** Suggestion[]

##### Parameters
| Name                  | Type                | Param Type | Description |
| --------------------- | ------------------- | ---------- | ----------- |
| searchText            | string              | URL        | The text to match against. Required. |
| matchType             | MatchType           | Query      | Should the search match items beginning with the search text, or containing it? DEFAULT: Begin |
| size                  | int                 | Query      | The number of records to retrieve.
| includeResourceTypes  | DrugResourceType[]  | Query      | The DrugResourceTypes to include. Default: All | 
| includeNameTypes      | TermNameType[]      | Query      | The name types to include. Default: All |
| excludeNameTypes      | TermNameType[]      | Query      | The name types to exclude. Default: All |

### Drugs
Used to retrieve drug definitions
* **Base URL:** `/Drugs`

#### GetById
Gets a drug definition by its ID.
* **URL Pattern:** `{id:long}`
* **Return Type:** DrugTerm

##### Parameters
| Name         | Type      | Param Type | Description |
| ----         | --------- | ---------- | ----------- |
| id           | long      | URL        | The ID of the term to fetch. Required. |

#### GetByName
Gets a drug definition by its `PrettyUrlName` field.
* **URL Pattern:** `{prettyUrlName}`
* **Return Type:** DrugTerm

##### Parameters
| Name          | Type      | Param Type | Description |
| ----          | --------- | ---------- | ----------- |
| prettyUrlName | string    | URL        | The PrettyUrlName of the term to fetch. Required. |

#### GetAll
Retrieves a portion of the overall set of drug definitions. This will return both DrugTerm and DrugAlias resource types by default.
* **URL Pattern:** _NONE_
* **Return Type:** DrugResourceResults

##### Parameters
| Name                  | Type                | Param Type | Description |
| --------------------- | ------------------- | ---------- | ----------- |
| size                  | int                 | Query      | The number of records to retrieve. Default: 100 |
| from                  | int                 | Query      | The offset into the overall set to use for the first record. Default: 0 |
| includeResourceTypes  | DrugResourceType[]  | Query      | The DrugResourceTypes to include. Default: All | 
| includeNameTypes      | TermNameType[]      | Query      | The name types to include. Default: All |
| excludeNameTypes      | TermNameType[]      | Query      | The name types to exclude. Default: None |
| requestedFields       | string[]            | Query      | The fields to be populated with this response. Default:  |


#### Expand
Retrieves a portion of the overall set of drug definitions that begin with a supplied starting character. This will return both DrugTerm and DrugAlias resource types by default.
* **URL Pattern:** `expand/{character}`
* **Return Type:** DrugResourceResults

##### Parameters
| Name                  | Type                | Param Type | Description |
| --------------------- | ------------------- | ---------- | ----------- |
| character             | string              | URL        | The starting character. Valid Options: A-Z or # for terms starting with number or symbol. Required |
| size                  | int                 | Query      | The number of records to retrieve. Default: 100 |
| from                  | int                 | Query      | The offset into the overall set to use for the first record. Default: 0 |
| includeResourceTypes  | DrugResourceType[]  | Query      | The DrugResourceTypes to include. Default: All | 
| includeNameTypes      | TermNameType[]      | Query      | The name types to include. Default: All |
| excludeNameTypes      | TermNameType[]      | Query      | The name types to exclude. Default: None |
| requestedFields       | string[]            | Query      | The fields to be populated with this response. Default:  |

>**_NOTE:_** The current search form would set includeNameTypes to be `['PreferredName', 'USBrandName']`

#### Search
Retrieves a portion of the overall set of drug definitions that match a specific search criteria. This will return only DrugTerms, but will match against the Drug Term's name OR any of its Aliases' Names.
* **URL Pattern:** `search/{query}`
* **Return Type:** DrugResourceResults

##### Parameters
| Name                  | Type                | Param Type | Description |
| --------------------- | ------------------- | ---------- | ----------- |
| query                 | string              | URL        | The search text. Required |
| matchType             | MatchType           | Query      | Should the search match items beginning with the search text, or containing it? DEFAULT: Begin |
| size                  | int                 | Query      | The number of records to retrieve. Default: 100 |
| from                  | int                 | Query      | The offset into the overall set to use for the first record. Default: 0 |
| requestedFields       | string[]            | Query      | The fields to be populated with this response. Default:  |

#### Count
Gets the total number of DrugTerms contained in the system.
* **URL Pattern:** `count`
* **Return Type:** int

##### Parameters
_NONE_
