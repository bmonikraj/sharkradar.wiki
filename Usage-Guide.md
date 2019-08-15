   Setting sharkradar up and running is quite easy. However, you'll be required to do some setup work at the client (micro-services, APIs etc) side. Every minute details which will guide you through a proper functioning sharkradar is explained below.

After sharkradar python package is installed successfully, we need to perform the following two actions.
1. Setting up sharkradar server.
2. Setting up your clients (micro-services, APIs et) to interact with the sharkradar.

**1. Setting up sharkradar server**

After sharkradar is installed using `pip install sharkradar`, run  the following command in a CLI.
`sharkradar --bind=<IP-addr>:<port>`. e.g `sharkradar --bind=127.0.0.1:5000`.

This will make sharkradar available and listen to incoming requests at the specified _port_ and _ip_ as shown above.

**2. Setting up your clients (micro-services, APIs et) to interact with the sharkradar.**

- Your micro-services/APIs should have the flexibility implement a method to use _health API_ of sharkradar.

- Client(micro-services) should send a health report with _params_ to sharkradar at some decided frequency in every last report sent. 

- If sharkradar doesn't receive the health report, after the threshold time provided by client in previous report, the client is removed from the list of registered services (_hence won't be considered for discovery_). 

- The health API requires a json object as its parameter which is a depicts different specifications of the micro-service/API . The json body should have the following key-values pair in it.

Following is a descrption of each _key_ of the parameter object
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

The micro-service should _run a infinite loop_ to call the health API of sharkradar at an interval of specified **health_interval**. If it fails to do so, it will automatically be deregistered by sharkradar and removed from list of registered services (_hence won't be considered for discovery_). 

So, basically there will be two infinite loops running for a micro-service now. First one is the running server itself and second one is the infinite loop running to send health report to sharkradar.

The sceond loop should be implemented to run as a background process along with the running main server loop of itself.

Below is a example implementation of the above mentioned steps by a micro-service in **python**.


This step is partially dependent on the languages/frameworks(Node.js, php, flask etc) used for writing the micro-services and APIs.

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

backProc = Process(target=sendHealth, args=())
backProc.start()
```

[A](https://github.com/bmonikraj/sharkradar/blob/165bdd22349d25fbb64cebdbaa3e7d92bef6b7a0/setup.py#L1-14)