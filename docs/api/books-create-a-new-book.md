---
layout: page
---

# Create a new book

Creates a [`book`](books.md) object in the database. The request body contains the details for the new book. You must specify the required properties for the book. 

## URL

```shell
{server_url}/books
```

## Method

POST

## Request headers

| Header name | Description | Required | Value |
| -------------- | ------ | ------------ |------------ |
| Content-Type | The format of the data to be posted. | Required | application/json |
| Authorization | Credentials for Basic authentication: a username and password, Base64-encoded. The mock service does not check them. | Required | `Basic <base64 of username:password>` |


## Request body

In the request body, specify a JSON representation of the [`book`](books.md) object. This table lists the properties that are required when you create a book. 

| Property name     | Type    | Required | Description                | 
| ----------------- | ------- | -------- | -------------------------- | 
| `user_id`   | integer or string | yes      | The ID of the user who owns the book. Send a seeded user's ID as an integer, such as `1`, and a generated user ID as a string, such as `"9340"`. |
| `title`           | string  | yes      | Title of the book.         |
| `author`          | string  | yes      | Author of the book.        |

## Sample request

The POST body should look something like this. You can change the values of each property.

**Example**

```json
{
    "user_id": 1,
    "title": "The Great Gatsby",
    "author": "F. Scott Fitzgerald"
}
```

## Return body

Example of the response. 

The title and author are same as what was used in the **Request body**. The `id` is automatically generated when the new book object is created. 

**Example**

```json
{
    "id": "9af1",
    "user_id": 1,
    "title": "The Great Gatsby",
    "author": "F. Scott Fitzgerald"
}
```
## Return status

| Status value | Return status | Description |
| ------------- | ----------- | ----------- |
| 201 | Created | User data created successfully. |
| 500 | Internal server Error | Invalid JSON. |
| ECONNREFUSED | N/A | Service is offline. Start the service and try again. |

## Related information

* [Security](quickstart.md#security)
