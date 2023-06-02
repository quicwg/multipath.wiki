This wiki tracks known implementations of QUIC with multipath extension and list public servers for testing. 

Please add your implementation below. Keep sorted alphabetically. 

## Note ##

If you are working on a QUIC implementation, please consider joining the [QUIC Developers Slack Channel](https://quicdev.slack.com/). Also, if possible, please set up a public server and publish its details below, so others can try and interoperate with your code.

## IETF QUIC Multipath

The following stacks implement the IETF QUIC with Multipath support. 

### Ericsson extension to aioquic

QUIC implementation with multipath extension based on [aioquic](https://github.com/aiortc/aioquic) (using Python and asyncio).

- **Language:** Python
- **transport parameter:**
- **Public server:**


### [quiche](https://github.com/cloudflare/quiche/pull/1310)

quiche is an implementation of the QUIC transport protocol as specified by the IETF. It provides a low level API for processing QUIC packets and handling connection state, while leaving I/O (including dealing with sockets) to the application. Example client and server are also provided.

Currently work-in-progress as a PR, [fork available](https://github.com/qdeconinck/quiche/tree/multipath).

- **Language:** Rust
- **Transport parameter:** 0xbabf interpreted as in draft-ietf-quic-multipath-03
- **Public server:** TBA


### [xquic](https://github.com/alibaba/xquic/tree/beta/multipath-ietf-draft-01)

XQUIC Library released by Alibaba is a cross-platform implementation of IETF QUIC and HTTP/3 protocol.
Note that multipath is implemented in separate branch. 

- **Language:** C
- **transport parameter:**
- **Public server:**

### [picoquic](https://github.com/private-octopus/picoquic)

A small(ish) implementation of QUIC in C, to explore the protocol and the API, for example for DNS over QUIC. Relies on PicoTLS for TLS 1.3. MIT license. Tested on Windows, Linux, FreeBSD/IOS.

- **Language:** C
- **Public server:** test.privateoctopus.com:4433 (server log accessible at https://test.privateoctopus.com/). Use port 4434 to test retries.
- **Vulnerability reporting:** https://github.com/private-octopus/picoquic/security/policy