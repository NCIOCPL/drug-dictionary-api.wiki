# 1. a-z expand

use expand type

```
{
    "query": {
        "term": { "first_letter": "m"}
    }
,"sort": ["term_name"]
, "size": 9999
, "_source": [ "term_name", "definition","pretty_url_name"]

}

{
    "query": {
        "term": { "first_letter": "#"}
    }
,"sort": ["term_name"]
, "size": 9999
, "_source": [ "term_name", "definition","pretty_url_name"]
}
```