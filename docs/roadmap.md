# Roadmap: 15 January – 14 February 2027

**Goal:** by mid-February, have a main portfolio project and be able to train, test and ship a model on my own.

**Project:** a detector of VPN tunnels in encrypted TCP traffic. The model sees only packet sizes, directions and gaps. Contents, addresses, ports and site names are hidden from it.

**The story:** I collected and published a dataset, got a high score, checked it for leaks and bias, and reported an honest result on a network and a server the model had never seen.

This project starts after my first one, handwriting recognition, where I learn how training works.

## Rules

- Problem first, theory second. A lecture is worth watching when the problem cannot be solved without it.
- About 12 hours a week are planned, with up to 3 more in reserve.
- Every stage has an industry example, a "before and after" number and five interview-style questions.
- I write the code for models, training and metrics myself. The AI agent gives hints and reviews.

## Data

| Mode | Label | Used for |
| --- | --- | --- |
| Ordinary HTTPS | regular | training and test |
| VLESS + REALITY + Vision | VPN | training and test |
| VLESS + REALITY + XHTTP over TCP | VPN | training and test |
| Another TCP tunnel: SSH or OpenVPN | VPN | **test only**: does the model recognize an unfamiliar VPN? |
| CESNET-TLS-Year22 | regular | **test only**: how many false alarms on someone else's network? |

Target number of connections, to be adjusted along the way:

| By the end of stage | Per mode |
| --- | --- |
| 1 | 100 |
| 2 | 1,000 |
| 3 | 2,000–5,000 |

### How not to fool myself

1. All classes in my own captures are recorded on one laptop, with one browser, mixed in time.
2. IP addresses, ports, site names and absolute time never become features.
3. The test server also hosts an ordinary website: same address and delay, different class.
4. Data is split by capture session, not by packet or by single connection.
5. The test set is put aside in advance. I look at it rarely and write down why each time.
6. I never capture other people's traffic. The server is separate and has no other users.

## Stage 1. First difference (15–19 January, 8 hours)

- **Problem:** collect 200 connections and tell VPN from ordinary HTTPS with a single rule, then with logistic regression.
- **In industry:** Cisco labels its training data on computers where it is known which program opened each connection. My script does the same: it knows which mode it switched on. [Article](https://blogs.cisco.com/security/how-the-endpoint-taught-the-firewall-to-name-processes/)
- **Learn on the way:** pandas, histograms, precision and recall on a rare class.
- **Done when:** there is a capture script, a table of connections and two numbers: the rule and the regression.

## Stage 2. A strong model and the hunt for cheating (20–25 January, 11 hours)

- **Problem:** design 15–30 features, train a random forest and gradient boosting. Then create a data leak on purpose and show how the score grows.
- **In industry:** Cloudflare looks for bots using features of a single request and of a group of requests. [Article](https://blog.cloudflare.com/residential-proxy-bot-detection-using-machine-learning/)
- **Learn on the way:** scikit-learn, Pipeline, trees, boosting, feature importance, grouped splits, the precision-recall curve.
- **Read:** [common pitfalls in scikit-learn](https://scikit-learn.org/stable/common_pitfalls.html) and the introduction of [The Sweet Danger of Sugar](https://arxiv.org/html/2507.16438v1).
- **Done when:** there is a table "split by packet, by connection, by session" and an explanation of the difference.

## Stage 3. A network that reads the sequence (26–31 January, 10 hours)

- **Problem:** feed the first 30 packets into a network: size, direction, gap. Train a 1D convolutional network and compare it with boosting.
- **In industry:** CESNET, the operator of the Czech research network, identifies services from similar sequences. [Paper](https://ar5iv.labs.arxiv.org/html/2202.11984)
- **Learn on the way:** convolution over a sequence, padding and masks, early stopping, experiment tracking.
- **Done when:** at least five experiments are compared and the best model is chosen. Boosting may win, and that is a result too.

## Stage 4. Reality check (1–6 February, 11 hours)

- **Problem:** test the model on an unfamiliar network, server and tunnel, and on ordinary CESNET traffic. Choose a threshold.
- **In industry:** Cloudflare checks its model against reliably labeled traffic, separately for browsers and networks. This is how it noticed a rise in false alarms on some networks. [Article](https://blog.cloudflare.com/monitoring-machine-learning-models-for-bot-detection/)
- **Learn on the way:** data shift, base rate, calibration, thresholds, confidence intervals.
- **Done when:** there is a table "where it works, where it breaks, and why" and a threshold with a clear cost of error.

## Stage 5. Demo and portfolio (7–14 February, 13 hours)

- **Problem:** a FastAPI service that takes a connection and returns a probability, with a page of ready-made examples.
- **In industry:** Cloudflare brought its model inference down to microseconds, because it runs on every request. [Article](https://blog.cloudflare.com/how-cloudflare-runs-ml-inference-in-microseconds/)
- **Learn on the way:** saving a model, identical data preparation in training and in the service, latency, monitoring.
- **Important:** the service does not accept captures from visitors, because they may contain personal data.
- **Done when:** the demo opens by link, starts with Docker, p50 and p95 latency are measured, and the README tells the whole story.

## If time runs short

1. Replace the demo page with screenshots and a short video.
2. Keep only one version of the convolutional network.

Stage 4 stays in any case: it is the reason for the project.

## Further reading

- [Fingerprinting Obfuscated Proxy Traffic with Encapsulated TLS Handshakes](https://www.usenix.org/conference/usenixsecurity24/presentation/xue-fingerprinting), USENIX Security 2024
- [OpenVPN is Open to VPN Fingerprinting](https://www.usenix.org/conference/usenixsecurity22/presentation/xue-diwen), USENIX Security 2022
- [Binary VPN Traffic Detection Using Wavelet Features and Machine Learning](https://arxiv.org/pdf/2502.13804), by authors from Budapest
- [ProxyTrace](https://github.com/braydos-h/ProxyTrace-0.8B): a similar project on REALITY + Vision, useful for its analysis of its own mistakes
- [CESNET DataZoo](https://github.com/CESNET/cesnet-datazoo): a tool for loading CESNET data
