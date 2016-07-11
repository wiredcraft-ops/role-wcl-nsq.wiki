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

#### Get NSQD Info
- Request `curl "http://127.0.0.1:4151/info"`
- Response `{"status_code":200,"status_txt":"OK","data":{"version":"0.3.8","broadcast_address":"dev-nsq-1","hostname":"dev-nsq-1","http_port":4151,"tcp_port":4150,"start_time":1466677641}}`

#### Get NSQLookupd Info
- Request `curl "http://127.0.0.1:4161/info"`
- Response `{"status_code":200,"status_txt":"OK","data":{"version":"0.3.8"}}`

#### Get the list of all known NSQD
- Request `curl http://127.0.0.1:4161/nodes`
- Response
  `{"status_code":200,"status_txt":"OK","data":{"producers":[{"remote_address":"[::1]:45061","hostname":"dev-nsq-1","broadcast_address":"dev-nsq-1","tcp_port":4150,"http_port":4151,"version":"0.3.8","tombstones":[false],"topics":["test"]},{"remote_address":"172.16.20.14:6287","hostname":"dev-nsq-3","broadcast_address":"dev-nsq-3","tcp_port":4150,"http_port":4151,"version":"0.3.8","tombstones":[],"topics":[]},{"remote_address":"172.16.20.13:61910","hostname":"dev-nsq-2","broadcast_address":"dev-nsq-2","tcp_port":4150,"http_port":4151,"version":"0.3.8","tombstones":[],"topics":[]}]}}`

#### Get the list of all topics
- Request `curl "http://127.0.0.1:4161/topics"`
- Response `{"status_code":200,"status_txt":"OK","data":{"topics":["test"]}}`

#### Get the list of all channels related to a topic
- Request `curl "http://127.0.0.1:4161/channels?topic=test"`
- Response `{"status_code":200,"status_txt":"OK","data":{"channels":["nsq_to_file"]}}`

#### Push message to a given topic
- Request `curl -d 'hello world 1' 'http://127.0.0.1:4151/put?topic=test'`
- Response `OK`

#### Get messages in the queue for a given topic
- Check which NSQD this topic belongs to:
  - Request `curl http://127.0.0.1:4161/lookup?topic=test`
  - Response `{"status_code":200,"status_txt":"OK","data":{"channels":[],"producers":[{"remote_address":"[::1]:45061","hostname":"dev-nsq-1","broadcast_address":"dev-nsq-1","tcp_port":4150,"http_port":4151,"version":"0.3.8"}]}}`
- Check how many messages in the queue in this NSQD for the given topic:
  - Request `curl http://127.0.0.1:4151/stats?topic=test&topic=test`
  - Response
    ```
    nsqd v0.3.8 (built w/go1.6.2)
    start_time 2016-06-23T18:27:21+08:00
    uptime 190h25m19.743428436s

    Health: OK

       [test           ] depth: 2     be-depth: 0     msgs: 2        e2e%:
    ```
  - Request `curl http://127.0.0.1:4151/stats?format=json`
  - Response
    ```
{u'data': {u'health': u'OK',
           u'start_time': 1466677641,
           u'topics': [{u'backend_depth': 0,
                        u'channels': [{u'backend_depth': 0,
                                       u'channel_name': u'nsq_to_file',
                                       u'clients': [{u'client_id': u'dev-nsq-1',
                                                     u'connect_ts': 1468210091,
                                                     u'deflate': False,
                                                     u'finish_count': 0,
                                                     u'hostname': u'dev-nsq-1',
                                                     u'in_flight_count': 0,
                                                     u'message_count': 0,
                                                     u'name': u'dev-nsq-1',
                                                     u'ready_count': 200,
                                                     u'remote_address': u'[::1]:27219',
                                                     u'requeue_count': 0,
                                                     u'sample_rate': 0,
                                                     u'snappy': False,
                                                     u'state': 3,
                                                     u'tls': False,
                                                     u'tls_cipher_suite': u'',
                                                     u'tls_negotiated_protocol': u'',
                                                     u'tls_negotiated_protocol_is_mutual': False,
                                                     u'tls_version': u'',
                                                     u'user_agent': u'nsq_to_file/0.3.8 go-nsq/1.0.5',
                                                     u'version': u'V2'},
                                                    {u'client_id': u'dev-nsq-3',
                                                     u'connect_ts': 1468210092,
                                                     u'deflate': False,
                                                     u'finish_count': 0,
                                                     u'hostname': u'dev-nsq-3',
                                                     u'in_flight_count': 0,
                                                     u'message_count': 0,
                                                     u'name': u'dev-nsq-3',
                                                     u'ready_count': 200,
                                                     u'remote_address': u'172.16.20.14:16109',
                                                     u'requeue_count': 0,
                                                     u'sample_rate': 0,
                                                     u'snappy': False,
                                                     u'state': 3,
                                                     u'tls': False,
                                                     u'tls_cipher_suite': u'',
                                                     u'tls_negotiated_protocol': u'',
                                                     u'tls_negotiated_protocol_is_mutual': False,
                                                     u'tls_version': u'',
                                                     u'user_agent': u'nsq_to_file/0.3.8 go-nsq/1.0.5',
                                                     u'version': u'V2'},
                                                    {u'client_id': u'dev-nsq-2',
                                                     u'connect_ts': 1468210093,
                                                     u'deflate': False,
                                                     u'finish_count': 0,
                                                     u'hostname': u'dev-nsq-2',
                                                     u'in_flight_count': 0,
                                                     u'message_count': 0,
                                                     u'name': u'dev-nsq-2',
                                                     u'ready_count': 200,
                                                     u'remote_address': u'172.16.20.13:23071',
                                                     u'requeue_count': 0,
                                                     u'sample_rate': 0,
                                                     u'snappy': False,
                                                     u'state': 3,
                                                     u'tls': False,
                                                     u'tls_cipher_suite': u'',
                                                     u'tls_negotiated_protocol': u'',
                                                     u'tls_negotiated_protocol_is_mutual': False,
                                                     u'tls_version': u'',
                                                     u'user_agent': u'nsq_to_file/0.3.8 go-nsq/1.0.5',
                                                     u'version': u'V2'}],
                                       u'deferred_count': 0,
                                       u'depth': 0,
                                       u'e2e_processing_latency': {u'count': 0,
                                                                   u'percentiles': [{u'quantile': 1,
                                                                                     u'value': 0},
                                                                                    {u'quantile': 0.99,
                                                                                     u'value': 0},
                                                                                    {u'quantile': 0.95,
                                                                                     u'value': 0}]},
                                       u'in_flight_count': 0,
                                       u'message_count': 2,
                                       u'paused': False,
                                       u'requeue_count': 0,
                                       u'timeout_count': 0}],
                        u'depth': 0,
                        u'e2e_processing_latency': {u'count': 0,
                                                    u'percentiles': [{u'quantile': 1,
                                                                      u'value': 0},
                                                                     {u'quantile': 0.99,
                                                                      u'value': 0},
                                                                     {u'quantile': 0.95,
                                                                      u'value': 0}]},
                        u'message_count': 2,
                        u'paused': False,
                        u'topic_name': u'test'}],
           u'version': u'0.3.8'},
 u'status_code': 200,
 u'status_txt': u'OK'}


    ```

### For more information about NSQD, please goes to page:
http://nsq.io/components/nsqd.html