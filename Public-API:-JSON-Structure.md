It's no secret that the public API uses JSON as a mean to send and receive data via AJAX. Although the public API is not very picky, there are still certain structures that you will need to get right. The API will also use JSON to communicate back to you as well. So this document provides you with the correct structures on how to deal with things.

# GET with AJAX and JSON

## Sending

Currently, you can only use GET method to obtain a token for a user. To send a request for a token, you must have the following setting:

- **data:** "get=token"
- **type:** GET
- **url:** Your server's URL
- **headers:** You must include "Authorization" as one of the header. 

    The header's content would be a string that represents the credential in this format: "BASIC " + btoa(username + ":" + password). btoa is an encryption function; you must consult your programming language's documentations to get the correct counterpart. So if your username is "JohnSmith" and your password is "swordfish", your headers must include this information:

    {"Authorization" : "BASIC " + btoa("JohnSmith:swordfish")}

## Receiving

Regardless whether you are successful or not, the server will send back information to you. If you are successful, you will get HTTP 200 or HTTP201. (HTTP 200 will be issued if the user already has a token on the server. HTTP 201 is for newly minted token.) Along with the HTTP code, you will also receive a JSON. The most important member is "token" which is where the token is handed to you.

In the case of failure, you will get HTTP 400 BAD REQUEST. The message may vary. In this case, you will **not** get a "token" in the data. The message is meant for the programmer, so it may not be the best idea to directly display it to the users.

So the best strategy for dealing with GET receiving data is to check for the token. Then, check the HTTP code and the message.

# POST with AJAX and JSON

## Sending

POST operation in this program is to write a datum on the Tangra server. To do so, you must first wrap the datum inside a JSON object. The JSON would have this structure:

- **datum:** The datum itself as a string.
- **study:** The name of the study. Use api_name of the study.
- **date:** This one is optional. 

    If omitted or 'now' is used, then the time when the datum arrives at the server will be used to write the datum into the server itself. Otherwise, if you want to use a specific date, you must format it in this way: "YYYY-MM-DD HH:MM:SS". The server will reject any badly formatted date.

Afterward, you stringify the JSON and then send it into the server along with these information in the request:

- **url:** Your server's URL
- **type:** POST
- **contentType:** "application/json"
- **headers:** You must put "Authentication" in the header. In this case, the format is as following:

    { "Authentication" : "Token " + token }

- **data:** Put the stringified JSON here.

## Receiving

If you are successful, the server will send HTTP 201 to you. So check for HTTP 201 code to see whether the datum is put into the server or not. Otherwise, you will get HTTP 400 series code.

Regardless of circumstance, you will get a JSON with a member named "detail." The content of "detail" is "success" if the operation is successful. Otherwise, you will see an error message there. Please note that the message is geared toward advanced users, and it may not be in your best interest to show it to the user.