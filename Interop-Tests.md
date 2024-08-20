# Implementations

## [mengelbart/roq](https://github.com/mengelbart/roq)

## [bbc/gst-roq](https://github.com/bbc/gst-roq)

## Meetecho

Not open source (yet?), but some background can be found in [this blog post](https://www.meetecho.com/blog/roq-n-roll/).

# Testcases

1. Client -> Server: Datagrams
2. Server -> Client: Datagrams
3. Client -> Server: 1 Packet per Stream
4. Server -> Client: 1 Packet per Stream
5. Client -> Server: Multiple Packets per Stream
6. Server -> Client: Multiple Packets per Stream
7. Multiple flows
8. Multiplexed RTP/RTCP using different flow IDs

# Matrix

| Server\Client  | mengelbart/roq    | bbc/gst-roq  | Meetecho    |
| -------------- | ----------------- | ------------ | ----------- |
| mengelbart/roq | 1,2,3,4           | 1,2,3*,4*,5  | 1,3         |
| bbc/gst-roq    | 1,2*,4*,6         | 1,2,3,4,5,6  |             |
| Meetecho       | 2,4,              |              | 1,2,3,4,5,6 |

*: Works but has issues, see TODOs in the list below.

# How to run each Combination

The following subsections list the basic commands for running the test cases listed above. For details on the respective implementation, please see the documentation of the implementation. Every implementation is responsible for its own documentation on how to build and run the interop test cases.

Each combination is listed as `server` - `client` with the first command to run the server and the second command to run the client:

## mengelbart/roq - mengelbart/roq

### 1. Client -> Server: Datagrams

```
./interop -server -ffmpeg
```

```
./interop -send -ffmpeg -datagrams
```

### 2. Server -> Client: Datagrams

```
./interop -server -ffmpeg -send -datagrams
```

```
./interop -ffmpeg
```

### 3. Client -> Server: 1 Packet per Stream

```
./interop -server -ffmpeg
```

```
./interop -ffmpeg -send
```

### 4. Server -> Client: 1 Packet per Stream

```
./interop -server -ffmpeg -send 
```

```
./interop -ffmpeg
```

### 5. Client -> Server: Multiple Packets per Stream

```
./interop -server -ffmpeg
```

```
TODO
```

### 6. Server -> Client: Multiple Packets per Stream

```
TODO
```

```
./interop -ffmpeg
```

### 7. Multiple flows

TODO

### 8. Multiplexed RTP/RTCP using different flow IDs

TODO

## mengelbart/roq - bbc/gst-roq

### 1. Client -> Server: Datagrams

```
./interop -server -ffmpeg
```

```
./bbc-gst-roq-interop.sh --client --send --datagram
```

### 2. Server -> Client: Datagrams

```
./interop -server -ffmpeg -send -datagrams
```

```
./bbc-gst-roq-interop.sh --client --receive --datagram
```

### 3. Client -> Server: 1 Packet per Stream

```
./interop -server -ffmpeg
```

TODO: Fix errors logged from mengelbart/roq

```
./bbc-gst-roq-interop.sh --client --send --stream-per-frame
```

### 4. Server -> Client: 1 Packet per Stream

```
./interop -server -ffmpeg -send
```

TODO: Fix lots of video corruption

```
./bbc-gst-roq-interop.sh --client --receive
```

### 5. Client -> Server: Multiple Packets per Stream

```
./interop -server -ffmpeg
```

```
./bbc-gst-roq-interop.sh --client --send --stream
```

### 6. Server -> Client: Multiple Packets per Stream

```
TODO
```

```
./bbc-gst-roq-interop.sh --client --receive
```


### 7. Multiple flows

TODO

### 8. Multiplexed RTP/RTCP using different flow IDs

TODO

## mengelbart/roq - Meetecho

TODO

## bbc/gst-roq - mengelbart/roq

### 1. Client -> Server: Datagrams

```
./bbc-gst-roq-interop.sh --server --receive --datagram
```

```
./interop -ffmpeg -datagrams -send
```

### 2. Server -> Client: Datagrams

```
./bbc-gst-roq-interop.sh --server --send --datagram
```

TODO: Gstreamer crash at the end of the stream?

```
./interop -ffmpeg
```

### 3. Client -> Server: 1 Packet per Stream

```
./bbc-gst-roq-interop.sh --server --receive
```

TODO: Fix crash

```
./interop -ffmpeg -send
```

### 4. Server -> Client: 1 Packet per Stream

```
./bbc-gst-roq-interop.sh --server --send --stream-per-frame
```

TODO: Gstreamer crash after a couple of seconds into the stream?

```
./interop -ffmpeg
```

### 5. Client -> Server: Multiple Packets per Stream

```
./bbc-gst-roq-interop.sh --server --receive
```

```
TODO
```

### 6. Server -> Client: Multiple Packets per Stream

```
./bbc-gst-roq-interop.sh --server --send --stream
```

```
./interop -ffmpeg
```

### 7. Multiple flows

### 8. Multiplexed RTP/RTCP using different flow IDs

## bbc/gst-roq - bbc/gst-roq

### 1. Client -> Server: Datagrams

```
./bbc-gst-roq-interop.sh --server --receive --datagram
```

```
./bbc-gst-roq-interop.sh --client --send --datagram
```

### 2. Server -> Client: Datagrams

```
./bbc-gst-roq-interop.sh --server --send --datagram
```

```
./bbc-gst-roq-interop.sh --client --receive --datagram
```

### 3. Client -> Server: 1 Packet per Stream

```
./bbc-gst-roq-interop.sh --server --receive
```

```
./bbc-gst-roq-interop.sh --client --send --stream-per-frame
```

### 4. Server -> Client: 1 Packet per Stream

```
./bbc-gst-roq-interop.sh --server --send --stream-per-frame
```

```
./bbc-gst-roq-interop.sh --client --receive
```

### 5. Client -> Server: Multiple Packets per Stream

```
./bbc-gst-roq-interop.sh --server --receive
```

```
./bbc-gst-roq-interop.sh --client --send --stream
```

### 6. Server -> Client: Multiple Packets per Stream

```
./bbc-gst-roq-interop.sh --server --send --stream
```

```
./bbc-gst-roq-interop.sh --client --receive
```

### 7. Multiple flows

TODO

### 8. Multiplexed RTP/RTCP using different flow IDs

TODO

## bbc/gst-roq - Meetecho

TODO

## Meetecho - mengelbart/roq

TODO

## Meetecho - bbc/gst-roq

TODO

## Meetecho - Meetecho

TODO
