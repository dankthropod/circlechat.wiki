The api documentation goes here

## Tweets
### All tweets
The /tweets URI returns a JSON string with all of the posts made. Here is an example:
```
{"isUser": false, "response": [{"id": 1, "content": "hello world"}, {"id": 2, "content": "Hello there #2"}, {"id": 3, "content": "hello there"}, {"id": 4, "content": "hello there #4"}]}
```

### Individual tweets by id
If you use the /tweets/<id> URI you will receive a JSON string with a specific post. If you send a GET request to /tweets/2, you will get the following:
```
{"id": 2, "content": "Hello there #2"}
```