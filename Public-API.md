Tangra has a public API which allows third party applications to send in information to a server. The API is geared toward advanced users, so some of the stuffs may sound some complicated.

# Quick Start

This section is meant to get started as soon as possible from your app.

## 1: Set up Your Tangra Server

Before you can use the public API, you will need to make sure that Tangra server has been set up. You will need to make sure that you have your URL for your server. Additionally, you will also need to set up your experiments, users, stages, and etc.

You do not need to be worried about the Token database base. If a user has no token when trying to obtain one, it will auto-generated.

## 2: Code Modification

The public API has made it simpler to send the data over from your own app to the server. However, before you can send in any data, you will need to get your user authenticated. Here is JQuery version of the authentication code:

    $.ajax({
        async: false,
        data:'get=token',
        url:"http://127.0.0.1:8000/api/",
        headers: {'Authorization': 'Basic ' + btoa(username +':'+ password)},
        success:function(data) { 
                    window.token=data['token'];
        },
        error:function(jqXHR) {
            alert(jqXHR.responseText);
        }
    });