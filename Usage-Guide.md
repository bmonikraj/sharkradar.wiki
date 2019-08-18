   Setting sharkradar up and running is quite easy. However, you'll be required to do some setup work at the client (micro-services, APIs etc) side. Every minute details which will guide you through a proper functioning sharkradar is explained below.

After sharkradar python package is installed successfully, we need to perform the following two actions.
1. Setting up sharkradar server.
2. Setting up your clients (micro-services, APIs etc) to interact with the sharkradar.

***

**1. Setting up sharkradar server**

After sharkradar is installed using `pip install sharkradar`, run  the following command in a CLI,
`sharkradar` for default usage.
Run `sharkradar --help` for custom options, as per your convenience.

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

* P.S. If some parameter(s) is/are missed in input json body, then default value of **0.0** will be assumed for **mem_usage, cpu_usage, nw_tput_bw_ratio, req_active_ratio, success_rate**. Rest parameters are strictly required.
**2. discovery API**

**API ENDPOINT**: `<hostname or ip of sharkradar>:<port of sharkradar>/discovery/<service_name>`

**METHOD**: `GET`

**INPUT**: (in path) `service_name` whose ip and port is desired.

**OUTPUT**: `A json object` constiting of _ip and port_ of desired _service name_, e.g {ip: "192.168.233.33", port:"9090"}

* This API can be used to fetch location of a client (ip and port) by `service name` which is registered with sharkradar.
* The address given is for the best (selected by a weight based priority algorithm) client with the asked `service name`.

e.g. `http://127.0.0.1:5000/discovery/<service_name>`

OUTPUT: `{ip: "192.168.233.33", port: "9090"}`

This step is partially dependent on the languages/frameworks(Node.js, php, flask etc) used for writing the micro-services and APIs.


***
### Implementation in Languages 

1. **Python**
```
#Sample code for using health API of sharkradar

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

#Sample code for using discovery API of  sharkradar

def discover(service_name):
       import requests
       r = requests.get(url = "URL of sharkrdar" + "/" + service_name)
       print(r) #A json object contining ip and port of desired service_name, e.g {ip:"192.168.233.33", port:"9090"}
```

2. **PHP**
```
//Sample code for using health API of  sharkradar

<?php
    // $pid is the PID of child
    $pid = pcntl_fork(); //create a child process
    if ($pid == -1) {
         die('Error while creating child process');
    } else if ($pid) {
         // Parent process
    } else {
         // Child process
         while(true){
   
           // Fetch/compute the Mem usage in %, CPU usage %, Network throughput ratio in %
           // Active Request ratio in %, Success rate of requests in % and save in variables, health_interval
           // mem, cpu, nwtp, arr, srr, n respectively (variable names can be as per your convenience)

           req_body = {}
           req_body->ip = '192.1.1.1'
           req_body->port = '20001'
           req_body->service_name = "service name"
           req_body->status = 'up'`
           req_body->mem_usage = strval(mem)
           req_body->cpu_usage = strval(cpu)
           req_body->nw_tput_bw_ratio =  strval(nwtp)
           req_body->req_active_ratio = strval(arr)
           req_body->success_rate = strval(srr)
           req_body->health_interval = strval(n)

           $data = json_encode(req_body)


           $url = 'URL of sharkradar';

           // use key 'http' even if you send the request to https://...       
          $options = array(
           'http' => array(
           'header'  => "Content-type: application/x-www-form-urlencoded\r\n",
           'method'  => 'PUT',
           'content' => http_build_query($data)
          ));
          $context  = stream_context_create($options);
          $result = file_get_contents($url, false, $context);
          if ($result === TRUE) { /* Handle error */ }
          }
          else{
          }

          sleep(n);//n is the health_interval
     }
?>

//Sample code for using discovery API of  sharkradar

<?php 
   $ch = curl_init();
   curl_setopt_array(
   $ch, array(CURLOPT_URL => 'URL of sharkradar'.'/'.service_name, CURLOPT_RETURNTRANSFER => true));
   $r = curl_exec($ch);
   echo $r; //A json object contining ip and port of desired service_name, e.g {ip:"192.168.233.33", port:"9090"}
?>
```

3. **NodeJs**
```
/* Function to send health every n seconds */

//Sample code for using health API of sharkradar

var request = require('request');

setInterval(function(){ 

        // Fetch/compute the Mem usage in %, CPU usage %, Network throughput ratio in %
        // Active Request ratio in %, Success rate of requests in % and save in variables, health_interval
        // mem, cpu, nwtp, arr, srr, n respectively (variable names can be as per your convenience)
        req_body = {}
        req_body['ip'] = '192.1.1.1'
        req_body['port'] = '20001'
        req_body['service_name'] = "service name"
        req_body['status'] = 'up'`
        req_body['mem_usage'] = mem.toString()
        req_body['cpu_usage'] = cpu.toString()
        req_body['nw_tput_bw_ratio'] =  nwtp.toString()
        req_body['req_active_ratio'] = arr.toString()
        req_body['success_rate'] = srr.toString()
        req_body['health_interval'] = n.toString()
        request.put({url:'URL of sharkradar' , form: req_body}, function(err,response,body){ /* ... */ })
}, n);

//Sample code for using discovery API of  sharkradar

function discover(service_name){
       r = request.get({`url:'URL of sharkradar' + '/' + service_name`}, function(err,response,body){ /* ... */ });
       console.log(r); //A json object contining ip and port of desired service_name, e.g {ip:"192.168.233.33", port:"9090"}
}
```

4. **Java**
```
```

Have you implementated in any other languages? Feel free to mail us with the implementation, we will update the same here (and won't forget to give you credits :smile: )