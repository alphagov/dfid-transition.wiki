`dfid-transition` uses the [asset manager](https://github.com/alphagov/asset-manager/) to hang on to its files. Hang on, though. Not so fast. It's not that simple. 

The asset-manager can:

* look after a file's bytes
* Mint a `content_id` for them
* Mint a URL at which the file will be served once virus scanned
* hang onto its `basename`, and infer a `content-type` from that `basename` when serving the file

It can't:

* Look after the title of a file or any metadata for you
* Accept a content type for the file (it will only ever infer it from the filename)

To put something into the asset manager, you call `create_asset`, passing a hash with a single member: `file`, which should behave like a system `File`.

That's not all we need to hang onto, though. We also need a title for the file so that `InlineAttachment`s can display some reasonable text. In our case we don't have titles for our attachments so we'll just display the `basename` again.

That means that in our `Document#to_json` we need the following form for attachments in order to ensure [specialist-publisher-rebuild](https://github.com/alphagov/specialist-publisher-rebuild) renders things properly:

```JSON
    "attachments": [
      {
        "url": "http://assets-origin.dev.gov.uk/media/57727845759b746538000002/digital.sketch",
        "title": "Digititle",
        "content_type": "application/octet-stream",
        "updated_at": "2016-06-28T13:18:35+00:00",
        "created_at": "2016-06-28T13:18:35+00:00",
        "content_id": "13037b3a-e32e-484f-97c9-1444d9e64c56"
      }
    ]
```

**NB** The `content_id` herein is not, as it might appear, an ID that can be exchanged for real content in either the `asset-manager` or the `publishing-api`. Rather, it's a [freshly-minted](https://github.com/alphagov/specialist-publisher-rebuild/blob/master/app/models/attachment.rb#L17) `SecureRandom.uuid` that's used by a [`detect`](https://github.com/alphagov/specialist-publisher-rebuild/blob/master/app/models/attachment_collection.rb#L9) in order to edit an asset that exists in a pre-existing document.