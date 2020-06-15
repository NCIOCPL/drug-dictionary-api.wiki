# 1. a-z expand

use expand type

When expanding a letter, use the form:
```   
{
                "query": {
                    "bool":{
                        "must": [
                    {"term": { "first_letter": "a"}},     
                    {  "terms": {"type": ["DrugAlias", "DrugTerm" ]}},
                    {  "terms": {"term_name_type": ["PreferredName",  "USbrandname"]}}
                    
                ],
                "must_not": {  "terms": {"term_name_type": []}}
              }
                }
            ,"sort": ["name"]
            , "size": 9999
            }

```

# 2. auto suggest
use autosuggest type
## Contain
```
{
    "query": {
        "bool":{
        "must": [
            {  "match_phrase": {"name._autocomplete": "dox"}},
            {  "terms": {"type": ["DrugAlias", "DrugTerm" ]}},
            {  "terms": {"term_name_type": ["PreferredName", "Synonym", "USbrandname", "Codename", "Chemicalstructurename","Abbreviation","Foreignbrandname","CASRegistryname","NSCnumber", "Lexicalvariant"]}}
        
        ],
        "must_not": [{   "prefix": {"name": "dox"}},
            {  "terms": {"term_name_type": []}}
                ]
              }
    }
    ,"sort": ["name"]
    , "size": 10
    }
```
## Begin with
API needs to make two separate queries in this order:
if first query returns >= 10 results, the second query is not needed.
if first query returns < 10 results, the second query's result is appended after first query's result. 
```
       {
        "query": {
            "bool":{
                "must": [
          {"prefix": {"name": "dox"}},
          {  "terms": {"type": ["DrugAlias", "DrugTerm" ]}},
          {  "terms": {"term_name_type": ["PreferredName", "Synonym", "USbrandname", "Codename", "Chemicalstructurename","Abbreviation","Foreignbrandname","CASRegistryname","NSCnumber", "Lexicalvariant"]}}
                ],
                "must_not": {  "terms": {"term_name_type": []}}
           }
          }
        ,"sort": ["name"]
        , "size": 10
        }
        
        {
            "query": {
                "bool":{
                "must": [
                    {  "match_phrase": {"name._autocomplete": "dox"}},
                    {  "terms": {"type": ["DrugAlias", "DrugTerm" ]}},
                    {  "terms": {"term_name_type": ["PreferredName", "Synonym", "USbrandname", "Codename", "Chemicalstructurename","Abbreviation","Foreignbrandname","CASRegistryname","NSCnumber", "Lexicalvariant"]}}         
                
                ],
                "must_not": [{   "prefix": {"name": "dox"}},
                    {  "terms": {"term_name_type": []}}
                        ]
                      }
            }
            ,"sort": ["name"]
            , "size": 10
            }
```

# 3. search
## Begin with
```
{
    "query":  { 
     "bool": {  
         "should": [
             { "bool": {
                 "must":[{"prefix": {"name": "kad"}},
                         {"term": {"type": "DrugTerm"}}
                 ]
                 }},
 
             {
                    "nested" : {
                        "path" : "aliases",
                        "query" : {
                            "prefix": {"aliases.name": "kad"}
                        }
                    }
              }
 ]
 }},
"sort": "name"
,"_source": ["name"]
 }
```

## Contain
```
{
    "query":  { 
     "bool": {  
         "should": [
             { "bool": {
                 "must":[{"match": {"name._contain": "dox"}},
                         {"term": {"type": "DrugTerm"}}
                 ]
                 }},
 
             {
                    "nested" : {
                        "path" : "aliases",
                        "query" : {
                            "match": {"aliases.name._contain": "dox"}
                        }
                    }
              }
 ]
 }},
 "sort": "name"
 ,"_source": ["name"]
 }
```

# 4. Get (specific match)
```
GET /drugv1/terms/37860
```

# 5. getAll
Get http request
```
           {
                "query": {
                    "bool":{
                        "must": [
                    {  "terms": {"type": ["DrugAlias", "DrugTerm" ]}},
                    {  "terms": {"term_name_type": ["PreferredName", "Synonym", "USbrandname", "Codename", "Chemicalstructurename","Abbreviation","Foreignbrandname","CASRegistryname","NSCnumber", "Lexicalvariant"]}} 
                    ]
                    }}
                ],
                "must_not": {  "terms": {"term_name_type": []}}
              }
                }
            ,"sort": ["name"]
            , "size": 9999
            }
``` 

# 6. Get Count

```
    GET /drugv1/terms/_count
    {
        "query": {
            "term": {"type": "DrugTerm" }
        }
    }
```

# 7. Get By Pretty URL Name
```
    POST /drugv1/terms/_search
    {
        "query": {
    	    "bool": {
                "must": [
                    { "term": { "pretty_url_name": "iodinated-contrast-agent" } },
                    { "term": { "type": "DrugTerm"} }
                ]
    	    }
    	}
    ,"sort": ["name"]
    , "from": 0
    }
```