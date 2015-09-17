### Nathan + Gray research on the JSON object we plan to receive from the Twitter API:

https://dev.twitter.com/rest/reference/get/statuses/user_timeline

Grab link in tweet:
"expanded_url": "https://dev.twitter.com/issues/485" => will return link from returned tweet in json obj.

Use tweeter's profile pic:
"profile_image_url": "http://a0.twimg.com/profile_images/2284174872/7df3h38zabcvjylnyfe3_normal.png"

Grab tweet (includes any links):
"text": "We are working to resolve issues with application management & logging in to the dev portal: https://t.co/p5bOzH0k"

var xmlHttp = new XMLHttpRequest();
xmlHttp.onreadystatechange = function() { 
if (xmlHttp.readyState == 4 && xmlHttp.status == 200)
  callback(xmlHttp.responseText);
}
xmlHttp.open("GET", theUrl, true); // true for asynchronous 
xmlHttp.send(null);