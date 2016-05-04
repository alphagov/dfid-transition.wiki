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



Create a new schema with your fields and optional search terms in `config/schema/document_types/dfid_research_output.json`

```
{
  "fields": [
    "country"
  ],
  # This field is noted as OPTIONAL https://github.com/alphagov/rummager/blob/532af2c128ef2471592db2b50d5fdcd6b62f2e51/config/schema/README.md#document-types
  "expanded_search_result_fields": {}
}

```

### Command

Running a rummager will populate the new indexes

```
$ vagrant@development:/var/apps/rummager$ RUMMAGER_INDEX=mainstream bundle exec rake rummager:migrate_index
```

The finder frontend should now successfully render eg. http://finder-frontend.dev.gov.uk/dfid-research-outputs

