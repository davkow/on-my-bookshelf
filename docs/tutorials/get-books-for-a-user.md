---
layout: page
---

# Tutorial: Get a list of books for a user

This tutorial shows you how to get a list of books associated with a specific user in the on-my-bookshelf service.

Expect this tutorial to take about 10 minutes to complete.

## Before you start

Make sure to complete the [Prerequisites for using the on-my-bookshelf Service](prereqs.md) on the development system you use for the tutorial.

This tutorial assumes you have set the `server_url` variable in Postman to `http://localhost:3000`. If you are **not** using variables in Postman, replace all occurrences of `{server_url}` in these examples with `http://localhost:3000`. For more information on using environments and variables in Postman, see [Using Variables inside Postman](https://blog.postman.com/using-variables-inside-postman-and-collection-runner/).

**Note:** The on-my-bookshelf service is a mock API that accepts requests without credentials, so the steps in this tutorial do not add an `Authorization` header. The reference pages list Basic Auth as required to show how a real service would work. For details, see [Security](../api/quickstart.md#security).

## Retrieve books for a specific user

Retrieving books for a specific user from the service requires sending a `GET` request to the appropriate endpoint with the ID of a user.

To retrieve books for a specific user:

1. Ensure your local service is running. If not, start it by navigating to the API directory and running the JSON server with the following command:

    ```shell
    cd <your-github-workspace>/on-my-bookshelf/api
    json-server -w on-my-bookshelf_simplified-db-source.json
    ```

1. Open the Postman app on your desktop.
1. Create a new request with the following values:
   * **METHOD**: GET
   * **URL**: `{server_url}/books?user_id=< >`
     
     Replace `< >` with the ID of the user of the books you want to retrieve.
     
   * **Example**: For the user ``"user_id": 1``, the URL is: 
   
     `{server_url}/books?user_id=1`
   * **Headers**: Key: `Content-Type`, Value: `application/json`

1. Click  **Send** to make the request.
1. Review the response body, which should contain an array of books associated with the specified user. Each book object should include many details, including `title` and `author`. 

    **Example**

    ```json
    [
        {
            "user_id": 1,
            "title": "Anna Karenina",
            "author": "Leo Tolstoy",
            "read_status": "read",
            "rating": 4,
            "book_status": "loaned",
            "id": "2"
        },
        {
            "user_id": 1,
            "title": "The Years",
            "author": "Annie Ernaux",
            "read_status": "reading",
            "rating": null,
            "book_status": "bookshelf",
            "id": "3"
        }
    ]
    ```

This completes the tutorial for getting books for a user.

## Other tutorial topics

 - [Tutorial: Search for a user by email, name, or ID](search-for-a-user-by-email.md)

 - [Tutorial: Add a new user](add-a-new-user.md)

 - [Tutorial: Add a new book](add-a-new-book.md)
