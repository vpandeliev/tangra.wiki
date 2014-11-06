Tangra has a public API which allows third party applications to send in information to a server. The API is geared toward advanced users, so some of the stuffs may sound some complicated.

# Quick Start

This section is meant to get started as soon as possible from your app.

## 1: Set up Your Tangra Server

Before you can use the public API, you will need to make sure that Tangra server has been set up. You will need to make sure that you have your URL for your server. Additionally, you will also need to set up your experiments, users, stages, and etc.

You do not need to be worried about the Token database base. If a user has no token when trying to obtain one, it will auto-generated.

## 2: Code Modification

The public API has made it simpler to send the data over from your own app to the server. As long as there are correct username and password attached to a POST request, you can send in the data into the server. However, this is insecure. Attaching username and password to every request is somewhat risky. In fact, we want to minimize the times that we need to attach username and password into our data.

The public API has an alternative security system: Token. To use the token, you must make a GET request to the server with a correct username and password. If everything is good, the server will send back a token. You should store this token in your app for a temporary basis. This is a JQuery code on how to get a token:

    $.ajax({
        async: false,
        data:'get=token',
        
        // Server's URL
        url:"http://127.0.0.1:8000/api/",
    
        // User's credentials
        headers: {'Authorization': 'Basic ' + btoa(username + ':' + password)},

        // Store the token upon success
        success:function(data) { 
            window.token=data['token'];
        },

        // Deal with failure
        error:function(jqXHR) {
            alert(jqXHR.responseText);
        }
    });

When you have your token, then you can send a datum like this:

    $.ajax({
        // Your server's URL
        url:"http://127.0.0.1:8000/api/",
        
        // Required! If you do not have these part, the API will fail.
        type:"POST",
        contentType:"application/json",

        // This is where you put the token in
        headers: {'Authorization': 'Token ' + window.token},

        // The server accepts JSON, so combine all information as a JSON and stringify it.
        data: JSON.stringify({
            'datum':'DATA',        // This is your data
            'study':'exp_1',       // The name of the study 
            'timestamp': 'now'}),  // Optional. Use 'now' or omit it to use the server's receival time.
        
        // Show a message when the operation is successful
        success: function(jqXHR) { 
            alert("You have sent over the data successfully!");
        },
                
        // Display the error message.
        error: function(jqXHR) {
            alert(jqXHR.responseText);
        }
    });