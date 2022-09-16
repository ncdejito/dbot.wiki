# dbot

Goal: Receive food delivery request with pickup and dropoff, send work to delivery robot Demo

![](https://raw.githubusercontent.com/ncdejito/dbot-learn/main/assets/demo.gif)

## Principles
* Resilient
* Scalable
* Maintainable
* Observable
* Cost-aware

## Services
* OrderTaker - api to send orders to orders database
* Dispatcher - takes orders from db, sends to available robot
* MessageBroker - central entity for comms between nodes
* OrdersDB
* RobotsDB

## Tech used
* Kubernetes - resilient (can autorestart if crashes), scalable (can spin multiple pods)
* RabbitMQ - resilient (if receiver crashes can wait until it spins back up), scalable (can spin multiple queues), observable (which services fail based on which queues are full)
* Terraform - scalable (can specify resources needed), cost aware (can give idea of how much resources cost using tools like infracost), maintainable (infrastructure as code)
* Redis - resilient (distributed), maintainable (can modify data structures)
* Go - scalable (builtin concurrency), maintainable (easier devops)

## Next steps
* Do k8s online tutorial to be able to visualize things
* Write tests.go as comments for now
* Setup local k8s cluster - minikube
* Send message from one pod to another pod
* Send message from ordertaker pod to rabbitmq pod
* Send message from rabbitmq pod to dispatcher pod
* Send message from ordertaker to rabbitmq to redis
* Write each service in Go
* Deploy services to k8s
* Communicate with the queue
* Collect to a database
* Deploy to infra using terraform