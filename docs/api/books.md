---
layout: page
---
# `book` resource

Base endpoint

```shell
{server_url}/books
```

Contains information about books stored for the users of the service.

To have a book in the service, the user must be added to
the service first.

## Resource properties

Sample `book` resource

```json

{
    "user_id": 2,
    "title": "Gigi",
    "author": "Colette",
    "read_status": "reading",
    "rating": null,
    "book_status": "bookshelf",
    "id": "1" 
}
```

| Property name | Type | Required | Description |
| ------------- | ----------- | ----------- | ---|
| `user_id` | integer or string | yes | ID of the user who owns the book. Corresponds to the `id` of a user resource. The seeded users have integer IDs `1` through `4`; send these as integers, such as `1`. Users you create have generated string IDs; send these as strings, such as `"9340"`. |
| `title` | string | yes | Title of the book. |
| `author` | string | yes | Author of the book. |
| `read_status` | string or null | no | Current reading status of the book. Possible values are one of: `read`, `reading`, `toread`, or `null`.  | 
| `rating` | integer or null | no  | Rating given to the book by owner. Possible values can be an integer from `1` through `5`, or `null`. | 
| `book_status` | string | no | Status of the book. Possible values are one of: `bookshelf`, `borrowed`, or `loaned`. |
| `id` | string  | yes | ID of the book. Always a string, such as `"1"` or a generated value like `"9af1"`. |

## Operations

The `book` resource supports these operations.

### GET (READ)

* [Get all books](books-get-all-books.md)

### POST (CREATE)

* [Create a new book](books-create-a-new-book.md)

### PATCH (UPDATE)

* [Update a book property](books-update-a-book-property.md)

### DELETE

* [Delete a book](books-delete-book.md)