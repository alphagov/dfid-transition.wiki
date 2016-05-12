# Specialist Publisher

## Create a new schema

For our new finder DFID research outputs place a new schema in `lib/documents/schemas/dfid_research_outputs.json`.


```
{
  "content_id": "af7c7cdb-1335-4f1c-b21c-b3c8bfec8a1b",
  "base_path": "/dfid-research-outputs",
  "format_name": "DFID Research Output",
  "name": "DFID Research Outputs",
  "description": "Find outputs from DFID research projects",
  "filter": {
    "document_type": "dfid_research_output"
  },
  "signup_content_id": "a062704c-f49d-4942-aaf4-c06d81ada3b8",
  "signup_copy": "You'll get an email each time an output is updated or a new output is published.",
  "organisations": ["db994552-7644-404d-a770-a2fe659c661f"],
  "topics": [
    "some/dummy-topic"
  ],
  "document_noun": "output",
  "facets": [
    {
        "key": "country",
        "name": "Country",
        "type": "text",
        "preposition": "called",
        "display_as_result_metadata": true,
        "filterable": true,
        "allowed_values": [
          {"label": "Azerbaijan", "value": "AZ"},
          {"label": "United Kingdom", "value": "UK"}
        ]
    },
    {
      "key": "published_date",
      "name": "Published",
      "short_name": "Published",
      "type": "date",
      "display_as_result_metadata": true,
      "filterable": false
    }
  ]
}
```

## Create a new model 

Within `app/models/dfid_research_output.rb`

```
class DfidResearchOutput < Document
  def self.publishing_api_document_type
   'dfid_research_output'
  end
end
```

## Define a new document type

This enables the menu item for the DFID Research Outputs under 'Finders' via the [`FormatStruct`](https://github.com/alphagov/specialist-publisher-rebuild/blob/master/app/controllers/application_controller.rb#L32).

Within `app/controllers/application_controller.rb`
```
def document_types
  data = {
     …
     "DFID Research Output" => DfidResearchOutput,
     …
  }
end
```

## Add an input for a new custom field
Within `app/views/metadata_fields/_dfid_research_outputs.html.erb`

```
<div class="form-group">
  <%= f.label :country %>
  <%= f.select :country, facet_options(f, :country), { include_blank: true }, { class: 'form-control' } %>
</div>
```

## Publish this finder upstream

When we add a new document with a new type of finder to Specialist Publisher our current understanding is that we need to manually push this to both the Publisher API and to Rummager using rake tasks. This allows the new content to appear in the finder.

```
$ vagrant@development:/var/apps/specialist-publisher-rebuild$ \
  bundle exec rake rummager:publish_finders \
  && bundle exec rake publishing_api:publish_finders \
  PUBLISH_PRE_PRODUCTION_FINDERS=1
```