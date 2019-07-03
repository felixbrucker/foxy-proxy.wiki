Here are some `config.yaml` examples to get you started:

### Multi-Chain Proxy with Burst Solo (using v2 API) and FoxyPool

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
      - name: 'FoxyPool'
        type: foxypool
        payoutAddress: 'your BHD payout address'
        weight: 11
```
---

### Multi-Chain Proxy with Burst Pool and FoxyPool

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
      - name: 'FoxyPool'
        type: foxypool
        payoutAddress: 'your BHD payout address'
        weight: 11
```
---


### Multi-Chain Proxy with Burst Pool and FoxyPool BHD + BOOM

```bash
listenAddr: '127.0.0.1:12345'
useMultiplePorts: false
proxies:
  - name: 'Burst-BHD'
    upstreams:
      - name: 'FoxyPool BOOM'
        type: foxypool
        url: 'https://boom.foxypool.cf/mining'
        payoutAddress: 'your BOOM payout address'
        weight: 9
      - name: 'Burstcoin Space Pool'
        mode: pool
        url: 'http://pool.burstcoin.space:8124'
        targetDL: 2592000
        weight: 10
      - name: 'FoxyPool BHD'
        type: foxypool
        payoutAddress: 'your BHD payout address'
        weight: 11
```
---

### Multi-Chain Proxy with Burst Pool and BHD Solo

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

### Multi-Chain Proxy with Burst Solo and BHD HDPool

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
      - name: 'BHD HDPool'
        mode: pool
        type: 'hdpool'
        accountKey: 'your account key'
        targetDL: 31536000
        weight: 11
```
---

### Multi-Chain Proxy with Burst Solo and BHD HDPool ECO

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
      - name: 'BHD HDPool ECO'
        mode: pool
        type: 'hdpool-eco'
        accountKey: 'your account key'
        targetDL: 31536000
        weight: 11
```
---

### Independant Proxies with Burst Pool and FoxyPool

```bash
listenAddr: '127.0.0.1:12345'
useMultiplePorts: false
proxies:
  - name: 'Burstcoin Space Pool'
    upstreams:
      - name: 'Burstcoin Space Pool'
        mode: pool
        url: 'http://pool.burstcoin.space:8124'
        targetDL: 2592000
        weight: 10
  - name: 'FoxyPool'
    upstreams:
      - name: 'FoxyPool'
        type: foxypool
        payoutAddress: 'your BHD payout address'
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