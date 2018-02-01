# Storage API: General Item Info

The Storage API uses a JSON object to represent individual file or folder items. These items are passed to and from the calls described below. Not all of the fields are always present or needed.

The items used in the API are similar but not the same as the [*.metadata files](http://remarkablewiki.com/index.php?title=Filesystem_layout#Metadata_file_format) located on the reMarkable device itself.

```
{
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
}
```
| Field | Type | Description |
| ------- | ----- | ---- |
| `ID`      | uuid  | The unique ID of this object. UUID-4 format. This is always required! |
| `Version` | integer | The item's version counting starts at `1` |
| `Message` | string  | This is used in API replies to return error messages regarding this item |
| `Success` | boolean | This is used in API replies to signal that an error occurred handling this item (=false) |
| `BlobURLGet` | string | The URL where the actual file data can be downloaded |
| `BlobURLGetExpires` | datetime | when above URL expires |
| `BlobURLPut` | string | Where the data for the file can be uploaded |
| `BlobURLPutExpires` | datetime | when above URL expires |
| `ModifiedClient` | datetime | The last modified date time as set on the client that created the item |
| `Type` | type | The type of the object. See below for available types
| `VissibleName` | string | The file's label. Yes, there is a typo in this key. |
| `CurrentPage` | integer | The currently open page, starting at `0` |
| `Bookmarked` | boolean | is this bookmarked? |
| `Parent` | uuid | The ID of the parent object or empty if this is a top level object |

The `Type` is sent as string using the following values:

  * `DocumentType` for Notebooks and Documents
  * `CollectionType` for Folders

datetimes are specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format.

Note that all calls accepting items as input, expect an array of items and will always return a corresponding array of items. However the example PHP implementation will always pass single items (eg. arrays of a single item) to make error handling easier.
