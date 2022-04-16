

The front-end code (client side) and the back-end code (server side) will communicate with each other through a custom REST API.

When the front end needs some data or info from the back end code it can ask for it by sending a GET request. When the front end has data it wants to send to the server (whether or not it wants any data back in return) it can send it in the form of a POST request. These GET and POST requests are sent to specific "end points", which are URLs defined by the server's REST API.

# JSON data

Data is sent back/fourth between the client and server in the form of [JSON](https://developer.mozilla.org/en-US/docs/Glossary/JSON) (JavaScript Object Notation) which is a `String` (text data) formatted in a way that resembles JavaScript objects. JavaScript's standard library includes a special `JSON` object which has a `JSON.stringify()` method for converting variables which contain objects into JSON formatted strings, as well as a `JSON.parse()` method for converting JSON formatted strings back into JavaScript objects. For example:

```js
   // here's a variable containing an object
   const data = {
     firstName: 'Gordon',
     lastName: 'Ramsay',
     age: 55,
     cookingStyles: ['French', 'Italian', 'British']
   }

   // convert the data into JSON
   const jsonStr = JSON.stringify(data)

  /*
    which means the jsonStr variable now contains a JSON formatted string like:
    '{"firstName":"Gordon","lastName":"Ramsay","age":55,"cookingStyles":["French","Italian","British"]}'
  */
   
   // convert the JSON string data back into a JavaScript object
   const back2data = JSON.parse(jsonStr)
```

## GET requests

At the time of this writing, there is 1 example GET request endpoint in our project, which is `/api/random-dog`, defined [here](https://github.com/net-art-and-cultures/net-artware-v3/blob/094490e1611fd836b18b8a1d1d5b733321ca0109/server-side/rest-api.js#L9-L18). Assuming you are running the development server locally, you can test this end point by visiting the following URL in your browser: [http://localhost:8000/api/random-dog](http://localhost:8000/api/random-dog), this URL will not return a webpage, it's a REST API URL so it will return JSON data, something like this:

```json
{
  "img": "https://images.dog.ceo/breeds/greyhound-italian/n02091032_989.jpg"
}
```

We can send a GET request from our client-side code by using the Web's [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) (see also notes on the class website for how to use this API in both the original [then(callback)](https://netnet.studio/?ex=61) style as well as the newer [async/await](https://netnet.studio/?ex=62) style).

Here's an example GET request we could send from our client side code (using the async/await style of the Web's Fetch API) over to our REST APIs endpoint:

```js
  async function example () {
    // send the request (&& await it's response)
    const req = await window.fetch('/api/random-dog')
    // extract the json data from the response the API sends back
    const obj = await req.json()
    // do something with that data (in this case, add an <img> element to the page)
    const img = document.createElement('img')
    img.src = obj.img
    document.body.appendChild(img)
  }
```

## POST requests

At the time of this writing, there is 1 example POST request endpoint in our project, which is `/api/data-url`, defined [here](https://github.com/net-art-and-cultures/net-artware-v3/blob/094490e1611fd836b18b8a1d1d5b733321ca0109/server-side/rest-api.js#L20-L33).

Unlike the GET request example, we can't test this in our browser, because our browser's URL bar can only send GET requests (not POST requests), so I've created a [menu item here](https://github.com/net-art-and-cultures/net-artware-v3/blob/main/client-side/js/functions/send.js) which converts all the pixel data in our canvas into a base64 encoded string and then creates a POST request (also using the Web's Fetch API) and sends that data to our server's REST API end point. At the moment that end point simply logs the data on the server side (ie. in your terminal, which is currently running the local server itself) and then sends a simple JSON object back to the client as a response.

Both the client side menu item as well as the server side REST API end point (linked above) have detailed comments explaining the code on either end. 




