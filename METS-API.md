# OCRD XML API

This document describes an application programming interface to the input and output format used for processes within the OCR-D project. The format itself is based on [METS]() as a container and for descriptive metadata and [PAGE XML]() for the content.


Input can be either a single METS XML file or a ZIP container with a single mets.xml plus referenced files


## Conventions

PAGE XML **MUST** always contain a single page per document

Coordinates are always relative to the full page.

Every METS file needs a `fileGrp USE="INPUT"`.

## `Mets`

### `listVariants`

Lists all variants, i.e. nested METS files used as `INPUT`. In the common case that there is no nesting, this will return just one variant with all the files listed in INPUT.

## `class MetsVariant`

### `List<Page> listInputs()`

If `fileGrp USE="INPUT"` contains `file mimetype="text/xml"`, parse them ([Page](#Page)) and list them.

Otherwise, if `fileGrp USE="INPUT"` contains `file mimetype="image/*"`, generate empty PAGE XML from these by
  * Creating an `pc:PcGts` and therein
  * an empty `pc:Page` element with `image="<URL>"`


### `Page getInput(i)`

### `List<Page> listOutputs()`

### `addOutput(Page page)`

## `class Page`

### `Image getImage()`

### `Image getAlternativeImage(type)`

## `class TextRegion`

### `Image getImage()`

## `class TextLine`

### `Image getAlternativeImage(type)`

