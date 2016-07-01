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

#### Push message to a given topic
- Request `curl -d 'hello world 1' 'http://127.0.0.1:4151/put?topic=test'`
- Response `OK`

#### Get messages in the queue for a given topic
- Check which NSQD this topic belongs to:
  - Request `curl http://127.0.0.1:4161/lookup?topic=test`
  - Response `{"status_code":200,"status_txt":"OK","data":{"channels":[],"producers":[{"remote_address":"[::1]:45061","hostname":"dev-nsq-1.sbuxcf.dev","broadcast_address":"dev-nsq-1.sbuxcf.dev","tcp_port":4150,"http_port":4151,"version":"0.3.8"}]}}`
- Request ``

### For more information about NSQD, please goes to page:
http://nsq.io/components/nsqd.html