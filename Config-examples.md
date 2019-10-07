Here are some `config.yaml` examples to get you started:

### Multi-Chain Proxy with FoxyPool

```bash
listenAddr: '127.0.0.1:12345'
useMultiplePorts: false
proxies:
  - name: 'Multi-Foxy'
    upstreams:
      - name: 'FoxyPool HDD'
        type: foxypool
        url: 'https://hdd.foxypool.cf:8443'
        payoutAddress: 'your HDD payout address'
        accountName: 'your desired name'
        coin: HDD
        weight: 7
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
        url: 'https://disc.foxypool.cf:8443'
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
