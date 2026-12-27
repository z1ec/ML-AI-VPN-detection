# Task 1. First difference

**When:** from 15 January, about 6 hours. It will be split into smaller steps before the start.
**Result:** 200 connections of my own and one rule that tells VPN from ordinary HTTPS.

## Why companies do it this way

Cisco trains a model that recognizes programs by their encrypted traffic. The most valuable part is not the model but the labels: they come from computers where it is known exactly which program opened each connection. [Read the article](https://blogs.cisco.com/security/how-the-endpoint-taught-the-firewall-to-name-processes/) and find the answer: why is a TLS fingerprint alone not enough?

## Step 1. Server (1–1.5 hours)

- Google Cloud, an `e2-small` machine in Europe, **Standard** network tier. Set a budget alert.
- Xray: VLESS + REALITY + Vision. XHTTP comes in the next task.
- An ordinary website on the same server, with several pages of different sizes.
- Nobody else uses the server.

The address, domain and keys are kept in `.env` and never reach git.

## Step 2. Capture script (2–2.5 hours)

Write a script that:

1. takes a list of 20–30 websites, including your own;
2. chooses a mode for each session: `direct` or `reality-vision`;
3. starts `tcpdump` on the external network interface of the Mac;
4. opens the websites in **the same browser** every time, changing only the proxy;
5. saves the capture and a session passport: number, mode, network, time, Xray version.

Conditions:

- Modes alternate at random, not "all regular first, then all VPN".
- At least five sessions per mode, some from home and some from a phone.
- Other programs on the Mac are closed.
- There is a pause between requests, so the websites are not overloaded.

Think before you start: what will the model remember if all VPN traffic is recorded in the evening over a phone, and all regular traffic in the morning at home?

## Step 3. Table of connections (1–1.5 hours)

Turn the captures into a table where one row is one TCP connection:

| Field | Meaning |
| --- | --- |
| `session_id`, `mode`, `network` | from the session passport, **not features** |
| `is_vpn` | label |
| `packets_up`, `packets_down` | number of packets in each direction |
| `bytes_up`, `bytes_down` | bytes in each direction |
| `duration` | duration |
| `sizes`, `directions`, `gaps` | first 30 packets: size, direction, gap |

The label depends on the mode and the address together. In VPN mode, a connection to your server is a tunnel. In direct mode, a connection to the same server is just a website. Drop connections made by other programs. Remove the addresses from the table once the labels are set.

`dpkt` or `scapy` can read the captures.

Check: pick three connections and compare them with Wireshark.

## Step 4. One rule (1 hour)

1. Draw histograms of 3–4 fields for both classes.
2. Choose one field and a threshold using half of the sessions.
3. On the other half, compute the confusion matrix, precision and recall yourself, without scikit-learn.

If you need the theory, find "Confusion Matrix" and "Sensitivity and Specificity" by StatQuest on YouTube.

## Done when

- [ ] there are about 100 connections per class, from at least five sessions each
- [ ] the table matches Wireshark for three connections
- [ ] there is a threshold, a confusion matrix, precision and recall on unseen sessions
- [ ] git contains no captures, keys or server address
- [ ] there is an entry in `docs/log.md`

## Questions to answer in the chat

1. Which field separates the classes best? Why do you think so?
2. Is it a property of the VPN or of the way you recorded the data?
3. Out of 1,000 connections, 10 are VPN. How many false alarms will your rule raise?
4. What changes if you look only at accuracy?
5. How does precision differ from recall? Which one matters more to a network administrator?

The rule may work badly, and that is fine. A perfect result is more suspicious: look for bias in the captures first.
