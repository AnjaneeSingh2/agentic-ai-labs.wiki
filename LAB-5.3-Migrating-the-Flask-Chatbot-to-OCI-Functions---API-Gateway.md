We updated the API Gateway because of the decision because we want to serve index.html directly from OCI Functions" instead of hosting the page separately (Object Storage, local file, etc.).

What changed

You asked the function itself to serve the page, so I added a GET branch inside web_func.py's handler() that reads and returns index.html. But writing that code into the function isn't enough on its own — the API Gateway won't send a request to your function unless it has a matching route for that path + method. The gateway and the function are two separate configurations:

<img width="592" height="119" alt="image" src="https://github.com/user-attachments/assets/e91960a7-03a2-4e3f-8e74-ad7e0a391ff8" />

Without adding the / GET route, a browser hitting https://.../chat/ would be rejected by the gateway itself — it'd never even reach your updated function code, no matter how correct that code is.

So the update was

Add a second route:

<img width="653" height="95" alt="image" src="https://github.com/user-attachments/assets/c1c04943-dece-4e19-b3a9-8b682235b3ce" />

Both routes point to the same function, since one function now handles both jobs (page-serving and chat-API) via the if method == "GET" ... elif method == "POST" ... branching inside web_func.py.

That's the full reason — it's the direct consequence of moving from "page hosted separately" to "page served by the function," which needs the gateway to know a GET / request is now a valid, routable thing.

<img width="766" height="452" alt="image" src="https://github.com/user-attachments/assets/2043a0ee-8229-4743-affa-67cf8ebb47e4" />
<img width="767" height="456" alt="image" src="https://github.com/user-attachments/assets/e5c867f5-68ee-465d-a10d-01b32a1936f1" />
<img width="748" height="256" alt="image" src="https://github.com/user-attachments/assets/f58b90cb-0bc6-4254-a9a0-5e22664e42b8" />

Then we had re-deployed our function again. Follow the steps present in LAB 5.2 and for extra just add our index.html file, the code is present and it's name is chatbot-wrapper-serverless

Use URL on web
```
https://k6b7gtcx4i4bdfiyr6qpkm5wei.apigateway.eu-frankfurt-1.oci.customer-oci.com/chat/
```

<img width="959" height="527" alt="image" src="https://github.com/user-attachments/assets/86162784-a56c-4e79-a8ef-b6b0b5a09b44" />


