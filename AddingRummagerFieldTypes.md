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

## Oddities

When adding new field we have seen that it doesn't always automatically automatically in `finder-frontend`. Steps I took to get the full list of countries to appear was:

* Start the whole stack using Bowler
* Patch the schemas to add countries in both Specialist Publisher and Rummager
* Index Rummager with both `RUMMAGER_INDEX=mainstream`
* Finder-frontend did not have the new countries
* Index Rummager with `RUMMAGER_INDEX=all` to rule out any differences
* I [republished] (https://github.com/alphagov/dfid-transition/wiki/Creating-a-New-Finder#publish-this-finder-upstream) my finder
* Finder-frontend still did not have the new countries
* I took finder-frontend out of bowler (adding it's dependencies to bowler instead to make it work)
* I got an error saying that search was unable to work on different facets that were in specialist-publisher's schema but not in Rummager
* Added Theme and Region to Rummager by adding `fields` in `config/schema/document_types/dfid_research_output.json` and as standalone field types in `config/schema/field_definitions.json`
* Reconfigured the stack to start with Bowler 
* Voila, countries is completely populated along with Themes and Regions.