`dfid-transition` uses the [asset manager](alphagov/asset-manager) to hang on to its files. Hang on, though. Not so fast. It's not that simple. 

The asset-manager can only look after a file, its bytes, hang onto its `basename`, and infer a `content-type` from that `basename`. To put something into the asset manager, you pass a hash with a single member: `file`, which should behave like a system `File`.

That's not all we need to hang onto, though. We also need a title for the file so that `InlineAttachment`s can display some reasonable text. In our case we don't have titles for our attachments so we'll just display the `basename` again.

