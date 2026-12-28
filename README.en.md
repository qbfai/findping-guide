# FindPing user guide

[Start a test](https://www.findping.com/en) · [Browse VPS nodes](https://www.findping.com/en/nodes) · [简体中文](README.md)

[FindPing](https://www.findping.com/) helps you compare VPS locations before buying a server. Test from the connection you plan to use, then check latency history for China Telecom, China Unicom and China Mobile during the hours that matter to you.

## Run your first test

1. Connect to the network you use most often. For a direct connection test, pause any VPN, proxy and large downloads.
2. Open the [homepage](https://www.findping.com/en) and select **Start from your network**. The default selection is a good starting point. Use the dropdown on the left of the button to test IPv4 and IPv6 separately.
3. Note the IDs of two or three low-latency nodes. Record timeouts and missing measurements separately.
4. Search the [node directory](https://www.findping.com/en/nodes) by ID, city or provider. Open a node and check recent trends and evening peaks for the carrier relevant to you.

## Choose between two datacenters

Suppose you use a remote development server at 9 pm. At noon, node A responds 10 milliseconds faster than B. You repeat the same test on the same connection that evening.

| Example node | Noon | Three evening tests | What stands out |
| --- | ---: | --- | --- |
| A | 38 ms | 45 ms, 162 ms, timeout | Wide variation |
| B | 48 ms | 52 ms, 56 ms, 54 ms | More consistent responses |

These numbers are illustrative. For an interactive terminal, B is worth testing first over a few more evenings. For large file transfers, compare upload and download speeds separately on nodes that support them.

## Read the measurements

| Metric | How to use it |
| --- | --- |
| Browser HTTPS time | Measures an application request. Keep the device, network and IP version the same when comparing nodes. |
| Carrier latency history | Shows trends from carrier probes to a datacenter. Your connection may take a different path. |
| Jitter and timeouts | Jitter describes variation in latency. A timeout means a test missed its deadline. It cannot tell you the packet loss rate. |
| Return route | On supported nodes, trace the path from the datacenter back to your public network endpoint. The outbound path can differ. |
| Upload and download | Check throughput in each direction. Bandwidth tests consume data, so check your allowance on metered connections. |

## Troubleshooting

**Why do my phone and laptop show different results?**

Check that both devices use the same Wi-Fi and IP version. A phone may switch to cellular data, while a laptop may use a proxy.

**Why is upload speed missing?**

Some nodes only offer downloads or latency checks. Leave missing values blank when comparing results.

**How do I report a problem?**

[Contact us](https://www.findping.com/en/contact) with the node ID, test time and time zone, carrier, IP version and browser. Hide IP addresses and personal information before sharing screenshots publicly.

[How measurements work](https://www.findping.com/en/about) · [Privacy policy](https://www.findping.com/en/privacy)
