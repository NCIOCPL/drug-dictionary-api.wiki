See https://github.com/NCIOCPL/glossary-api/wiki/Requirements-for-Dictionary-Search for general search requirements.

Drug Dictionary Specific Requirements:
* A-Z listing shows Drugs whose term names begin with that letter, as well as alias for US Brand Name in the list.
* When doing a search in the drug dictionary - for when user selects starts with or contains, we should use alias as part of the search for both types of search. (currently, contains with results do not search alias - but we should fix this bug)
* Additionally, we should return drugs whose term name matches and whose alias names matches -- currently, alias name type is not restricted to US brand name (its all aliases), but should it be?
* for Drug, autocomplete results include begin with and contain.

Expand:
* Drug a-z (aka expand in the URL) results are currently sorted by termname + aliasname (US brand name only)