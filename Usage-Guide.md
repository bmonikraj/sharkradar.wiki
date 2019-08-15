   Setting sharkradar up and running is quite easy. However, you'll be required to do some setup work at the client (micro-services, APIs etc) side. Every minute details which will guide you through a proper functioning sharkradar is explained below.

After sharkradar python package is installed successfully, we need to perform the following two actions.
1. Setting up sharkradar server.
2. Setting up your clients (micro-services, APIs et) to interact with the sharkradar.

**1. Setting up sharkradar server**

After sharkradar is installed using `pip install sharkradar`, run  the following command in a CLI.
`sharkradar --bind=<IP-addr>:<port>`. e.g `sharkradar --bind=127.0.0.1:5000`.

This will make sharkradar available and listen to incoming requests at the specified _port_ and _ip_ as shown above.

**2. Setting up your clients (micro-services, APIs et) to interact with the sharkradar.**

Your micro-services/APIs should have the flexibility implement a method to use _health API_ of sharkradar. Client(micro-services) should send a health report with _params_ to sharkradar at some decided frequency in every last report sent. If sharkradar doesn't receive the health report, after the threshold time provided by client in previous report, the client is removed from the list of registered services (_hence won't be considered for discovery_). 

The health API requires a json object as its parameter which is a depicts different specifications of the micro-service/API . The json body should have the following key-values pair in it.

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

_Below is a example implementation of the above mentioned steps by a micro-service in **python**._


`from flask import Flask`
`import requests `
`import random`
`import time`
`from multiprocessing import Process`
`from datetime import datetime`


`app = Flask(__name__)`

`SERVICE = "S1"`
`INSTANCE = "I1"`
`URL = "http://127.0.0.1:5000/health"`
`HEALTH_INTERVAL = '30'`
`print(SERVICE, INSTANCE)`

`@app.route("/", methods = ["GET"])`
`def hii():`
	`return "Hii I am service:{0} instance:{1}".format(SERVICE, INSTANCE)`


`def sendHealth():`
	`MU = random.random()*100.0`
	`CU = random.random()*100.0`
	`NW = random.random()*100.0`
	`RAR = random.random()*100.0`
	`SR = random.random()*100.0`

	`req_body = {}`
	`req_body['ip'] = '127.0.0.1'`
	`req_body['port'] = '21001'`
	`req_body['service_name'] = SERVICE`
	`req_body['status'] = 'up'`
	`req_body['mem_usage'] = str(MU)`
	`req_body['cpu_usage'] = str(CU)`
	`req_body['nw_tput_bw_ratio'] =  str(NW)`
	`req_body['req_active_ratio'] = str(RAR)`
	`req_body['success_rate'] = str(SR)`
	`req_body['health_interval'] = HEALTH_INTERVAL`

	`r = requests.put(url = URL , data = req_body)`

	`now = datetime.now()`
	`current_time = now.strftime("%Y-%m-%d %H:%M:%S")`
	`print("Sent health data at {0} for {1}:{2}".format(current_time, SERVICE, INSTANCE))`
	`print(r.text)`

`def healthLoop():`

	`while True:`

		`sendHealth()`

		`time.sleep(int(HEALTH_INTERVAL))`
		
`if __name__ == '__main__':`
	`backProc = Process(target=healthLoop, args=())`
	`backProc.start()`
	`app.run(debug = True, host = "0.0.0.0", port = 21001)`



   







This step is partially dependent on the languages/frameworks(Node.js, php, flask etc) used for writing the micro-services and APIs.