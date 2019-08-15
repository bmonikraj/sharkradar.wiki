   Setting sharkradar up and running is quite easy. However, you'll be required to do some setup work at the client (micro-services, APIs etc) side. Every minute details which will guide you through a proper functioning sharkradar is explained below.

After sharkradar python package is installed successfully, we need to perform the following two actions.
1. Setting up sharkradar server.
2. Setting up your clients (micro-services, APIs etc) to interact with the sharkradar.

***

**1. Setting up sharkradar server**

After sharkradar is installed using `pip install sharkradar`, run  the following command in a CLI.
`sharkradar --bind=<IP-addr>:<port>`. e.g `sharkradar --bind=127.0.0.1:5000`.

This will make sharkradar available and listen to incoming requests at the specified _port_ and _ip_ as shown above.

***

**2. Setting up your clients (micro-services, APIs et) to interact with the sharkradar.**

Each client is provided with two APIs of sharkradar, i.e   _health API_ (registry) and _discovery API_ (discovery).

Usage and implementation of each API is completely described below.

1. **health API** 

**API ENDPOINT**: `<hostname or ip of sharkradar>:<port of sharkradar>/health`

**METHOD**: `PUT`

**INPUT**: (in request body) `A json object`. Keys and description are depicted below

**OUTPUT**: `True | False`, denoting if request was successfully processed by sharkradar or not.

* Your client (micro-services/APIs) should have the flexibility to implement a method to use _health API_ of sharkradar. e.g sendHealth() (see example code implementation below.) 

* Client should send a health report with required _params_ to sharkradar at some decided frequency/time-interval decided by the client itself. Request type is **"PUT"**

* If sharkradar doesn't receive the health report before the threshold time-interval provided by client in previous report is crossed, the client is removed from the list of registered services (_hence won't be considered for discovery_). 

* The health API requires a _json object as its input parameter_ which depicts different specifications of the micro-service/API . The json body should have the following key-values pair in it.

Following is a descrption of each _key_ of the input parameter object
* **ip** - ip address associated with micro-service
* **port** - port associated with micro-service
* **service_name** - unique name of the micro-service
* **status** - status (up/down) sent from the micro-service. If micro-service is running, then `status:"up"` always
* **mem_usage** - current memory usage by the micro-service in %
* **cpu_usage** - current CPU usage by the micro-service in %
* **nw_tput_bw_ratio** - current network throughput by the micro-service in %
* **req_active_ratio** - no. of requests currently being processed / Max. no. of request can be processed in %
* **success_rate** - Fraction of requests successfully served in %
* **health_interval** - The time interval in seconds specified by the micro-service at which it will send health report to service R/D continuously

* The micro-service should _run an infinite loop_ to call the health API of sharkradar with required input json object at an interval of specified by **health_interval**. If it fails to do so, it will automatically be deregistered by sharkradar and removed from list of registered services (_hence won't be considered for discovery_). 

_So, basically there will be two infinite loops running for a micro-service now. First one is the running server itself and second one is the infinite loop running to send health report to sharkradar._

* The sceond loop should be implemented to run as a **background process** along with the running main server loop of itself.

* When your client make its first health API call to sharkradar , it gets itself registred with sharkradar and is available for _discovery_ provided that it send health report to sharkradar regularly.

* _So, just keep sharkradar happy by sending it regular health report of your client :D._

**2. discovery API**

**API ENDPOINT**: `<hostname or ip of sharkradar>:<port of sharkradar>/discovery/<service_name>`

**METHOD**: `GET`

**INPUT**: (in path) `service_name` whose ip and port is desired.

**OUTPUT**: `A json object` constiting of _ip and port_ of desired _service name_, e.g {ip: "192.168.233.33", port:"9090"}

* This API can be used to fetch location of a client (ip and port) by `service name` which is registered with sharkradar.
* The address given is for the best (selected by a weight based priority algorithm) client with the asked `service name`.

e.g. `http://127.0.0.1:5000/discovery/<service_name>`

OUTPUT: `{ip: "192.168.239.42", port: "8080"}`

This step is partially dependent on the languages/frameworks(Node.js, php, flask etc) used for writing the micro-services and APIs.


***
### Implementation in Languages 

1. **Python**
```
def sendHealth(n):
    """ Function to send health every n seconds """

    import requests
    from multiprocessing import Process

    while True:
        #
        #
        # Fetch/compute the Mem usage in %, CPU usage %, Network throughput ratio in %
        # Active Request ratio in %, Success rate of requests in % and save in variables
        # mem, cpu, nwtp, arr, srr respectively (variable names can be as per your convenience)
        #
        #
        req_body = {}
        req_body['ip'] = '192.1.1.1'
        req_body['port'] = '20001'
        req_body['service_name'] = "service name"
        req_body['status'] = 'up'`
        req_body['mem_usage'] = str(mem)
        req_body['cpu_usage'] = str(cpu)
        req_body['nw_tput_bw_ratio'] =  str(nwtp)
        req_body['req_active_ratio'] = str(arr)
        req_body['success_rate'] = str(srr)
        req_body['health_interval'] = str(n)
        r = requests.put(url = "URL of sharkradar" , data = req_body)
        time.sleep(n)

backGroundProc = Process(target=sendHealth, args=())
backGroundProc.start()
```

2. **PHP**
```
```

3. **NodeJs**
```
""" Function to send health every n seconds """
var request = require('request');
setInterval(function(){ 
        req_body = {}
        req_body['ip'] = '192.1.1.1'
        req_body['port'] = '20001'
        req_body['service_name'] = "service name"
        req_body['status'] = 'up'`
        req_body['mem_usage'] = str(mem)
        req_body['cpu_usage'] = str(cpu)
        req_body['nw_tput_bw_ratio'] =  str(nwtp)
        req_body['req_active_ratio'] = str(arr)
        req_body['success_rate'] = str(srr)
        req_body['health_interval'] = str(n)
        request.put({url:'URL of sharkradar', form: req_body}, function(err,response,body){ /* ... */ })
}, n);
```

4. **Java**
```
```

Have you implementated in any other languages? Feel free to mail us with the implementation, we will update the same here (and won't forget to give you credits :smile: )