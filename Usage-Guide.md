   Setting sharkradar up and running is quite easy. However, you'll be required to do some setup work at the client (micro-services, APIs etc) side. Every minute details which will guide you through a proper functioning sharkradar is explained below.

After sharkradar python package is installed successfully, we need to perform the following two actions.
1. Setting up sharkradar server.
2. Setting up your clients (micro-services, APIs et) to interact with the sharkradar.

**1. Setting up sharkradar server**

After sharkradar is installed using `pip install sharkradar`, run  the following command in a CLI.
`sharkradar --bind=<IP-addr>:<port>`. e.g `sharkradar --bind=127.0.0.1:8080`.

This will make sharkradar available and listen to incoming requests at the specified port and ip as shown above.

**2. Setting up your clients (micro-services, APIs et) to interact with the sharkradar.**

Your micro-services/APIs should have the flexibility implement a method to use _health API_ of sharkradar. Client should send a health report with _params_ to sharkradar at some decided frequency in every last report sent. The required paramaters are described in detail below.

The parameters to call health API of sharkradar are :-
* p1
* p2

This step is partially dependent on the languages/frameworks(Node.js, php, flask etc) used for writing the micro-services and APIs.