# Rummager
## Adding new field types

Ensure the new document type is indexable by including it in `config/schema/indexes/mainstream.json` based on previous [PR](https://github.com/alphagov/rummager/pull/539/files).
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

Define the new field type for all in `config/schema/field_definitions.json`
```
{  
  "country": {
    "type": "identifiers"
  }
}
```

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