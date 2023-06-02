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


### [xquic](https://github.com/alibaba/xquic/tree/beta/multipath-ietf-draft-01)

XQUIC Library released by Alibaba is a cross-platform implementation of IETF QUIC and HTTP/3 protocol.
Note that multipath is implemented in separate branch. 

- **Language:** C
- **transport parameter:**
- **Public server:**

[picoquic](https://github.com/private-octopus/picoquic)

A small(ish) implementation of QUIC in C, to explore the protocol and the API, for example for DNS over QUIC. Relies on PicoTLS for TLS 1.3. MIT license. Tested on Windows, Linux, FreeBSD/IOS.

- **Language:** C
- **Public server:** test.privateoctopus.com:4433 (server log accessible at https://test.privateoctopus.com/). Use port 4434 to test retries.
- **Vulnerability reporting:** https://github.com/private-octopus/picoquic/security/policy