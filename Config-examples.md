Here are some `config.yaml` examples to get you started:

### Multi-Chain Proxy with FoxyPool

```bash
listenAddr: '127.0.0.1:12345'
useMultiplePorts: false
proxies:
  - name: 'Multi-Foxy'
    upstreams:
      - name: 'FoxyPool BURST'
        type: foxypool
        url: 'https://burst.foxypool.cf'
        payoutAddress: 'your BURST payout address'
        accountName: 'your desired name'
        coin: BURST
        weight: 8
      - name: 'FoxyPool BOOM'
        type: foxypool
        url: 'https://boom.foxypool.cf'
        payoutAddress: 'your BOOM payout address'
        accountName: 'your desired name'
        coin: BOOM
        weight: 9
      - name: 'FoxyPool LHD'
        type: foxypool
        url: 'https://lhd.foxypool.cf'
        payoutAddress: 'your LHD payout address'
        accountName: 'your desired name'
        weight: 10
        coin: LHD
      - name: 'FoxyPool DISC'
        type: foxypool
        url: 'https://disc.foxypool.cf'
        payoutAddress: 'your DISC payout address'
        accountName: 'your desired name'
        coin: DISC
        weight: 11
      - name: 'FoxyPool BHD'
        type: foxypool
        url: 'https://bhd.foxypool.cf'
        payoutAddress: 'your BHD payout address'
        accountName: 'your desired name'
        coin: BHD
        weight: 12
```
---

### Multi-Chain Proxy with Burst Solo (using v2 API) and FoxyPool BHD

```bash
listenAddr: '127.0.0.1:12345'
useMultiplePorts: false
proxies:
  - name: 'Burst-BHD'
    upstreams:
      - name: 'Burst Solo'
        mode: solo
        type: burst-grpc
        url: 'your-wallet-ip:8121'
        passphrases:
          'yourAccountId': 'your passphrase'
        targetDL: 86400
        weight: 10
      - name: 'FoxyPool BHD'
        type: foxypool
        payoutAddress: 'your BHD payout address'
        accountName: 'your desired name'
        weight: 11
```
---


### Multi-Chain Proxy with Burst Pool and FoxyPool BHD

```bash
listenAddr: '127.0.0.1:12345'
useMultiplePorts: false
proxies:
  - name: 'Burst-BHD'
    upstreams:
      - name: 'Burstcoin Space Pool'
        mode: pool
        url: 'http://pool.burstcoin.space:8124'
        targetDL: 2592000
        weight: 10
      - name: 'FoxyPool BHD'
        type: foxypool
        payoutAddress: 'your BHD payout address'
        accountName: 'your desired name'
        weight: 11
```
---

### Multi-Chain Proxy with FoxyPool BURST and BHD Solo

```bash
listenAddr: '127.0.0.1:12345'
useMultiplePorts: false
proxies:
  - name: 'Burst-BHD'
    upstreams:
      - name: 'FoxyPool BURST'
        type: foxypool
        url: 'https://burst.foxypool.cf'
        payoutAddress: 'your BURST payout address'
        accountName: 'your desired name'
        coin: BURST
        weight: 10
      - name: 'BHD Solo'
        isBHD: true
        mode: solo
        url: 'http://user:pass@your-wallet-ip:8732'
        targetDL: 86400
        weight: 11
```
---

### Multi-Chain Proxy with Burst Solo and BHD Solo

```bash
listenAddr: '127.0.0.1:12345'
useMultiplePorts: false
proxies:
  - name: 'Burst-BHD'
    upstreams:
      - name: 'Burst Solo'
        mode: solo
        url: 'http://your-wallet-ip:8125'
        passphrases:
          'yourAccountId': 'your passphrase'
        targetDL: 86400
        weight: 10
      - name: 'BHD Solo'
        isBHD: true
        mode: solo
        url: 'http://user:pass@your-wallet-ip:8732'
        targetDL: 86400
        weight: 11
```
---

### Multi-Chain Proxy with FoxyPool BURST and BHD HDPool

```bash
listenAddr: '127.0.0.1:12345'
useMultiplePorts: false
proxies:
  - name: 'Burst-BHD'
    upstreams:
      - name: 'FoxyPool BURST'
        type: foxypool
        url: 'https://burst.foxypool.cf'
        payoutAddress: 'your BURST payout address'
        accountName: 'your desired name'
        coin: BURST
        weight: 10
      - name: 'BHD HDPool'
        mode: pool
        type: 'hdpool'
        accountKey: 'your account key'
        targetDL: 31536000
        weight: 11
```
---

### Multi-Chain Proxy with FoxyPool BURST and BHD HDPool ECO

```bash
listenAddr: '127.0.0.1:12345'
useMultiplePorts: false
proxies:
  - name: 'Burst-BHD'
    upstreams:
      - name: 'FoxyPool BURST'
        type: foxypool
        url: 'https://burst.foxypool.cf'
        payoutAddress: 'your BURST payout address'
        accountName: 'your desired name'
        coin: BURST
        weight: 10
      - name: 'BHD HDPool ECO'
        mode: pool
        type: 'hdpool-eco'
        accountKey: 'your account key'
        targetDL: 31536000
        weight: 11
```
---

### Independant Proxies with FoxyPool

```bash
listenAddr: '127.0.0.1:12345'
useMultiplePorts: false
proxies:
  - name: 'FoxyPool BURST'
    hideUpstreamName: true
    upstreams:
      - name: 'FoxyPool BURST'
        type: foxypool
        url: 'https://burst.foxypool.cf'
        payoutAddress: 'your BURST payout address'
        accountName: 'your desired name'
        coin: BURST
        weight: 10
  - name: 'FoxyPool BHD'
    hideUpstreamName: true
    upstreams:
      - name: 'FoxyPool BHD'
        type: foxypool
        payoutAddress: 'your BHD payout address'
        accountName: 'your desired name'
        weight: 11
```
---

### Multi-Chain Proxy with Burst Solo and BHD HPool

```bash
listenAddr: '127.0.0.1:12345'
useMultiplePorts: false
proxies:
  - name: 'Burst-BHD'
    upstreams:
      - name: 'Burst Solo'
        mode: solo
        url: 'http://your-wallet-ip:8125'
        passphrases:
          'yourAccountId': 'your passphrase'
        targetDL: 86400
        weight: 10
      - name: 'BHD HPool'
        type: 'hpool'
        accountKey: 'your account key'
        weight: 11
```