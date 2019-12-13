# 1. a-z expand

use expand type

When expanding a letter, use the form:
```
{
    "query": {
        "term": { "first_letter": "m"}
    }
,"sort": ["expand_name"]
, "size": 9999
, "_source":  [ "e_term_name", "is_term_name", "expand_name", "e_definition","e_pretty_url_name"]
}
```

When expanding for the '#' character, use the form:
```
{
    "query": {
        "term": { "first_letter": "#"}
    }
,"sort": ["expand_name"]
, "size": 9999
, "_source":  [ "e_term_name", "is_term_name", "expand_name", "e_definition","e_pretty_url_name"]
}
```

# 2. auto complete
use autocomplete type
## Contain
```
{
"query": {
    "bool":{
    "must": {  "match": {"autocomplete_name._autocomplete": "nanob"}},
    "must_not": {   "prefix": {"autocomplete_name": "nanob"}}
  }
}
,"sort": ["autocomplete_name"]
, "_source": ["autocomplete_name", "a_term_id"]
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
  "prefix": {"autocomplete_name": "nanob"}
  }
,"sort": ["autocomplete_name"]
, "_source": ["autocomplete_name", "a_term_id"]
, "size": 10
}

{
"query": {
    "bool":{
    "must": {  "match": {"autocomplete_name._autocomplete": "nanob"}},
    "must_not": {   "prefix": {"autocomplete_name": "nanob"}}
  }
}
,"sort": ["autocomplete_name"]
, "_source": ["autocomplete_name", "a_term_id"]
, "size": 10
}
```

# 3. search
## Begin with
```
{
"query": {
    "bool": {
      "should":[
     {"prefix": {"term_name": "interleukin"}},
     {"prefix": {"alias.name": "interleukin"}}
      ]
    }
  }
,"sort":["term_name"]
, "_source": [ "term_name", "alias",  "definition","pretty_url_name", "related_resources"]
, "size": 9999
}
```
## Contain
```
{
"query": {

    "bool": {
      "should":[
     {"match": {"term_name._contain": "interleukin"}},
     {"match": {"alias.name._contain": "interleukin"}}
      ]
    }
  }
,"sort":["term_name"]
, "_source": [ "term_name", "alias",  "definition","pretty_url_name", "related_resources"]
, "size": 9999
}
```

# 4. Get (specific match)
```
GET /drugv1/terms/37860
```

# 5. getAll
Get http request
```
/drugv1/terms/_search?size=9999&pretty
``` 

# 6. Get Count
Gets the total number of glossary terms matching the criteria, substituting
1. `{dictionary}`, the name of the desired dictionary.
2. `{language}`, the two digit language code.
3. `{audience}`, either "patient" or "healthprofessional".

This uses _count API instead of _search API 
```
drugv1/terms/_count
```