# Rummager

## Adding new field types

### Indexing

Ensure the new document type is included in the index rake task by including it in `config/schema/indexes/mainstream.json`. Based on the approach seed previously [PR](https://github.com/alphagov/rummager/pull/539/files).
```
{
  "document_types": [
    {
      ...
      "dfid_research_output",
      ...
    }
  ]
}
```

### Field definition

Define the new field type for all in `config/schema/field_definitions.json`
```
{  
  "country": {
    "type": "identifiers"
  }
}
```

### Search 

TODO: What do these `expanded_search_result_fields` values actually provide? We suspected the intention for these was to provide the options to filter content in `finder-frontend` however that has proven false. It appears to be populating these options from the finders `allowed values` as defined within `specialist-publisher`.

Create a new schema with your fields and optional search terms in `config/schema/document_types/dfid_research_output.json`

```
{
  "fields": [
    "country"
  ],

  "expanded_search_result_fields": {
    "country": [
      {
        "label": "United Kingdom",
        "value": "UK"
      },
      {
        "label": "Azerbaijan",
        "value": "AZ"
      }
    ]
  }
}

```

Running a rummager migration will populate the new indexes

```
$ vagrant@development:/var/apps/rummager$ RUMMAGER_INDEX=mainstream bundle exec rake rummager:migrate_index
```

The finder frontend should now successfully render eg. http://finder-frontend.dev.gov.uk/dfid-research-outputs

