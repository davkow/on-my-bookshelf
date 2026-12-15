---
layout: page
---

# on-my-bookshelf service API

This is a mock API to simulate the REST interface of an imaginary service. 

This API can be integrated with applications that allow people to track their books. Developers can add their own additional features and apply their own branding.

## Overview

Get a comprehensive understanding of the service by reading the [Overview](overview.md).

## Get started

Start using the service by completing set up and making a first API call, which are both covered in the [Quickstart](api/quickstart.md).

## Quick reference

See every resource, field, operation, and status code on one page in the [Quick reference](quick-reference.html).

For what the service is, when to use it, how to set it up, and common mistakes, see the [Product quick reference](product-quick-reference.html).

## Tutorials

You can learn how to do common tasks with the on-my-bookshelf Service. 

**Before** starting any tutorial, you need to first set up a development system. Complete instructions:<br> 
[Prerequisites for using the on-my-bookshelf Service](tutorials/prereqs.md)

### List of tutorials
- [Get a list of books for a user](tutorials/get-books-for-a-user.md)
- [Add a new book](tutorials/add-a-new-book.md)
- [Add a new user](tutorials/add-a-new-user.md)
- [Search for a user by email, name, or ID](tutorials/search-for-a-user-by-email.md)

## API reference docs

Detailed descriptions of the service's resources.

The API reference docs refer to a `{server_url}` when they
refer to the URL of a resource. The `{server_url}` value depends on the installation of the service.

When running a local test, the `{server_url}` is
generally `http://localhost:3000`.

* [`user` resource](api/user.md)
* [`book` resource](api/books.md)
* [Handling errors](api/error-handling.md)
