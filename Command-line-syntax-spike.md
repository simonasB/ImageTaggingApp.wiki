- ImageTaggingApp tag [path] --apis --destination --min-confidence --config-file

  - path - might be folder name or file name or file wildcard
     - file list generation should be reusable through api's and unit testable
     - wildcard - might start with simple * support and go to full glob support

  - apis - apis list to use to tag, default only microsoft
  - destination - where to write tag info - to image exiff data or database
  - min-confidence - write only if confidence is more than specified, default is 80%
  - config-file - where api credentials are stored, default is application folder, file name config.json
    - also specify api limits

