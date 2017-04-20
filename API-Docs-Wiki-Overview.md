This is a Wiki for the API Test docs. It will cover the following information:

* API Reference
* API User 

## API Reference
The _API Reference_ documentation must include the following information:
1. Resource description.
2. Endpoints and methods.
3. Parameters.
4. Example request submission.
5. Example request response.
6. Status and error codes.

Here are some example error codes:

|   Error code   |   Description   |
|   ----------   |   -----------   |
|   400   |   The query is malformed; the message will give further details of how.   |
|   4112   |   The beach ID was not found in the lookup.  |

7. Code sample.

Here is an example code sample:

```<!DOCTYPE html>
<head>
<script src="http://code.jquery.com/jquery-2.1.1.min.js"></script>
<script>
var settings = {
  "async": true,
  "crossDomain": true,
  "dataType": "json",
  "url": "https://simple-weather.p.mashape.com/surfreport/25",
  "method": "GET",
  "headers": {
    "accept": "application/json",
    "x-mashape-key": "APIKEY"
  }
}
$.ajax(settings).done(function (response) {
  console.log(response);
  $("#surfheight").append(response.query.results.channel.surf.height);
});
</script>
</head>
<body>
<h2>Surf Height</h2>
<div id="surfheight"></div>
</body>
</html>
```

## API User
The _API User_ documentation must include the following information:
1. Overview.
2. Getting started - inc 'Hello World' tutorial?
3. Authorization keys.
4. Response and error codes.
5. Code samples and tutorials.
6. Quick reference.
7. Common tasks for users and real business scenarios for the API.