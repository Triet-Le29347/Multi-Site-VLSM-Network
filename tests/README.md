# Connectivity Tests

Each site's PC ran `ipconfig` and then pinged every router interface, switch management address, and the other sites' PCs. Full output is in the linked files.

| Test PC | IP address | Default gateway | Full output |
|---|---|---|---|
| LA-PC | 10.99.27.129/26 | 10.99.27.190 | [LA-PC.txt](LA-PC.txt) |
| NY-PC | 10.99.27.1/25 | 10.99.27.126 | [NY-PC.txt](NY-PC.txt) |
| MIA-PC | 10.99.27.193/28 | 10.99.27.206 | [MIA-PC.txt](MIA-PC.txt) |

The first ping to some destinations dropped a packet while ARP entries populated, so those targets were pinged again and all replied with 0% loss.

## Example: LA-PC to MIA-PC

```
C:\Users\user>ping 10.99.27.193

Pinging 10.99.27.193 with 32 bytes of data:
Reply from 10.99.27.193: bytes=32 time=4ms TTL=125
Reply from 10.99.27.193: bytes=32 time=7ms TTL=125
Reply from 10.99.27.193: bytes=32 time=5ms TTL=125
Reply from 10.99.27.193: bytes=32 time=5ms TTL=125

Ping statistics for 10.99.27.193:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

The TTL of 125 (down from 128) shows the packet crossed three routers: LA, NY, then Miami.
