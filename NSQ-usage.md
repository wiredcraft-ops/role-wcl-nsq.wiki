## The basics of NSQ

### The ports of NSQ servers binds to

#### NSQD
* 4150
* 4151

#### NSQ Admin
* 4171

### NSQ Lookupd
* 4160
* 4161

### The common usage of NSQ which help you debug

#### Ping NSQD
- Request `curl http://127.0.0.1:4151/ping`
- Response `OK`

#### Get the list of all known NSQD
- Request `curl http://127.0.0.1:4161/nodes`
- Response
    ```
    {"status_code":200,"status_txt":"OK","data":{"producers":[{"remote_address":"[::1]:45061","hostname":"dev-nsq-1","broadcast_address":"dev-nsq-1","tcp_port":4150,"http_port":4151,"version":"0.3.8","tombstones":[false],"topics":["test"]},{"remote_address":"172.16.20.14:6287","hostname":"dev-nsq-3","broadcast_address":"dev-nsq-3","tcp_port":4150,"http_port":4151,"version":"0.3.8","tombstones":[],"topics":[]},{"remote_address":"172.16.20.13:61910","hostname":"dev-nsq-2","broadcast_address":"dev-nsq-2","tcp_port":4150,"http_port":4151,"version":"0.3.8","tombstones":[],"topics":[]}]}}
    ```


#### Push message to a given topic
- Request `curl -d 'hello world 1' 'http://127.0.0.1:4151/put?topic=test'`
- Response `OK`

#### Get messages in the queue for a given topic
- Check which NSQD this topic belongs to:
  - Request `curl http://127.0.0.1:4161/lookup?topic=test`
  - Response `{"status_code":200,"status_txt":"OK","data":{"channels":[],"producers":[{"remote_address":"[::1]:45061","hostname":"dev-nsq-1","broadcast_address":"dev-nsq-1","tcp_port":4150,"http_port":4151,"version":"0.3.8"}]}}`
- Check how many messages in the queue in this NSQD for the given topic:
  - Request `curl http://127.0.0.1:4151/stats?topic=test`
  - Response
    ```
    nsqd v0.3.8 (built w/go1.6.2)
    start_time 2016-06-23T18:27:21+08:00
    uptime 190h25m19.743428436s

    Health: OK

       [test           ] depth: 2     be-depth: 0     msgs: 2        e2e%:
    ```


### For more information about NSQD, please goes to page:
http://nsq.io/components/nsqd.html