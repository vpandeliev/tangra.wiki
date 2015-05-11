Tangra allows outside apps to be hooked up with the server itself via the use of the public API. This will allow a user's data on the app to be transmitted to Tangra. Before hooking up your apps though, you should be aware of certain things.

Firstly, you should use https instead of http. By using http, you are allowing the connection to be easily intercepted.

Secondly, Tangra server will accept two methods of authentication: Basic and Token. Token is highly recommended over Basic because it is much more secure. For Basic Authentication, your users' credential can easily be intercepted and decrypted. However, there might be cases where you cannot simply embed the token into your app. In these cases, you still want to minimize the use of Basic Authentication. To do so, you may use Basic Authentication once to request a Token from the server and then store the token and use it for later communications.

If you need to request for a token, you must first send a request in the following format. (If you do not need to request for one, please skip to **Sending Data** section.)

# Obtaining a Token

## Requesting for a token

To get a token for a future use, you must put a code in your app that send a GET of the following format to Tangra:

- **data:** "get=token"
- **url:** Your server's URL

The request is using Basic Authorization, so you must also include authorization information as well. Each programming language will have its own way of including information, so please read up specific documentation on how to do so. Regardless of programming language though, your headers will have the following format:

- **headers:** {"Authorization" : "BASIC " + btoa(username + ":" + password)}

btoa() here is a Base64 encryption function. username is the username of the user and password is the user's password.

Here is an example code of how to obtain a token in jQuery:

    $.ajax({
      async: false,
      data:'get=token',
      url: server_api,
      headers: {'Authorization': 'Basic ' + btoa(username +':'+ password)},
      success:function(data) { 
        window.token=data['token'];
        alert("Successful!");
      },
      error:function(jqXHR) {
        alert("Failure! Please check the message below:\n" + jqXHR.responseText);
      }
    });

## Receiving Token

Once you have sent a request to the server, it will send back information to you. If you are successful, you will get HTTP 200 or HTTP201 (HTTP 200 will be issued if the user already has a token on the server. HTTP 201 is for newly minted token.). Along with the HTTP code, you will also receive a JSON. Inside the JSON, there should be a field named "token." The data inside the field is the token that can be used for later communication, so extract it and stores it somewhere. It is highly recommended to store the token as a temporary value.

In the case of failure, you will get HTTP 400 BAD REQUEST and a JSON file which includes a field named "detail". The field can point you to where the error may occur. You will **not** get a field named "token." The JSON file is only useful for error diagnosis.

# Sending Data

## Sending

First make a string created by stringifying a JSON object with the following format:

- **datum:** The datum itself as a string.
- **study:** The name of the study. Use api_name of the study.
- **stage:** The stage of the study. Use url of the stage.
- **date:** The date and time when the datum is sent. It must be formatted as "YYYY-MM-DD HH:MM:SS" or simply use "now" as the value. This field is also optional. If you use "now" or omit the field, the server will use its own current time as the timestamp for the data. Poorly formatted date will cause the server to reject the data.

Afterward, send a POST request with the following information:

- **data:** The string generated stringifying the JSON object.
- **url:** Your server's URL
- **contentType:** "application/json"
- **headers:** You must put "Authorization" in the header. In this case, the format is as following:

    { "Authorization" : "Token " + token }

token is the token is the token that you have obtained or included in the app earlier.

Note that you can also substitute the Token authentication system here by using the Basic Authentication. But this approach should be avoided due to security concerns.

Here is an example of how you send a datum into the server:

    $.ajax({
            async:true,

            // Sever URL
            url:"http://127.0.0.1:8000/api/",

            // Required! If you do not have these part, the API will fail.
            type:"POST",
            contentType:"application/json",

            // Your token
            headers: {'Authorization': 'Token ' + '{{ token }}'},         
            
            data: JSON.stringify({ "datum":{"x":mouseX, "y":mouseY},
                                   "study":"demo",
                                   "stage":"js_game",
                                   "timestamp":"now"}),
                
            // Display the error message if failed.
            error: function(jqXHR) {
                alert(jqXHR.responseText);
            },
        });

## Receiving

Once you have sent the request, you will receive a HTTP code and a JSON. If you are successful, the server will send HTTP 201 to you. Otherwise, you will get HTTP 400 series messages.

The JSON contains a field named "detail." The content of "detail" is "success" if the operation is successful. Otherwise, you will see an error message there. Please note that the message is geared toward advanced users, and it may not be in your best interest to show it to the user.