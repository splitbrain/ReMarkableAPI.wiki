This is the interesting API. The current endpoint is document-storage-production-dot-remarkable-production.appspot.com, but the Service Discovery should be used to make sure that the right one is used.

All requests should be made with a Bearer authentication header.

## Listing Files

    GET https://document-storage-production-dot-remarkable-production.appspot.com/document-storage/json/2/docs

The response is a JSON encoded array of file objects:

```json
[{
	"ID": "10280264-2546-4319-a150-0cd02ca69c2d",
	"Version": 2,
	"Message": "",
	"Success": true,
	"BlobURLGet": "",
	"BlobURLGetExpires": "0001-01-01T00:00:00Z",
	"ModifiedClient": "2018-01-24T21:02:59.624624Z",
	"Type": "CollectionType",
	"VissibleName": "Projects",
	"CurrentPage": 0,
	"Bookmarked": false,
	"Parent": "6d6ad886-5d8d-4b3e-aa6f-b05d46d31e83"
},...]
```

* `ID` the unique ID of this object
* `Version` the version, increased on every open/edit/close cycle on the tablet
* `Message` FIXME maybe filled when Success is false?
* `Success` FIXME when is this false?
* `BlobURLGet` FIXME probably the download URL, empty for the `docs` request
* `BlobURLGetExpires` when above URL expires, always in the past for the `docs` request
* `ModifiedClient` the last modified datetime
* `Type` the type of the object
  * `DocumentType` for Notebooks
  * `CollectionType` for Folders
  * FIXME what else?
* `VissibleName` the actual name. Yes, there is a typo in this key.
* `CurrentPage` the currently open page, starting at 0
* `Bookmarked` is this bookmarked?
* `Parent` the ID of the parent object or empty if this is a top level object

## Updating Meta-Data

## Adding a Folder

## Adding a File

## Deleting an Item

## Downloading a File