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