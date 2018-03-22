# METS API

Input can be either a single METS XML file or a ZIP container with a single mets.xml plus referenced files

## Conventions

PAGE XML **MUST** always contain a single page per document

Coordinates are always relative to the full page.

Every METS file needs a `fileGrp USE="INPUT"`.

## `Mets`

### `listPages`

If `fileGrp USE="INPUT"` contains `file mimetype="text/xml"`, parse them ([Page](#Page)) and list them.

Otherwise, if `fileGrp USE="INPUT"` contains `file mimetype="image/*"`, generate empty PAGE XML from these by
  * Creating an `pc:PcGts` and therein
  * an empty `pc:Page` element with `image="<URL>"`

## `Page`

### `image`

### `getAlternativeImage(comments)`

## Images, Regions and Coordinates

