# API concepts

A short guide to how APIs work, with examples from a Postman collection. Calls 1 to 4 use a free test API, and call 5 starts the FreshFlow workflow.

## What an API is

An API is a messenger that lets two software applications communicate and exchange information.

For example, when you order food in a delivery app, the app sends your order to the restaurant's system through an API.

## Parts of a request

When an application asks another application for something through an API, it sends a request.

- **Method:** what you want to do (GET, POST, PUT, or DELETE).
- **URL:** the address where you send the request.
- **Headers:** extra information, such as the data type or an API key.
- **Body:** the data you send, used with POST and PUT.

## Parts of a response

The server processes the request and sends back a response.

- **Status code:** a number that tells you if it worked, such as 200, 201, or 404. See [HTTP status codes](http-status-codes.md).
- **Body:** the data that comes back, usually in JSON.

## JSON in one minute

JSON is a simple text format for storing and exchanging data between applications.

It has six types: string (text), number, boolean (true or false), null (no value), object (key and value pairs in curly brackets), and array (a list in square brackets).

```json
{
  "title": "FreshFlow stock alert",
  "userId": 1,
  "sent": true,
  "readAt": null,
  "tags": ["stock", "alert"]
}
```

## The 5 calls in the Postman collection

| # | Call | Method | What it shows |
|---|---|---|---|
| 1 | Get all posts | GET | A list of items (200 OK) |
| 2 | Get one post | GET | One item by its ID (200 OK) |
| 3 | Create a post | POST | Sending JSON, getting 201 Created |
| 4 | Delete a post | DELETE | Removing an item |
| 5 | FreshFlow - Create content | POST | Starting the FreshFlow n8n workflow through a webhook |

## Try the collection yourself

1. Download `postman/freshflow-api-basics.postman_collection.json` from this repository.
2. In Postman, select **Import** and choose the file.
3. Calls 1 to 4 work straight away, because they use a free test API.
4. For call 5, create an environment with a variable named `freshflow_webhook_url` and paste your own n8n webhook URL. The URL in the file is only a placeholder.
