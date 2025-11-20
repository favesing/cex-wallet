# 测试

## 生成密钥对

```shell
curl -X POST http://localhost:3003/generate-keypair
```


## 快速开始

 cast code 0x5FbDB2315678afecb367f032d93F642f64180aa3


 cast code --rpc-url https://mainnet.infura.io/v3/30fc79e7cb54423c8918e5f35782de39 \ 0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48

# privateKey
0xb56f5b44e3ade3e9604a9bf7da7c119efddbf5d1c565a4a72aa079723af71989 = 64 = 66-2(0x)

# publicKey = toHex(secp256k1.getPublicKey(privateKey.slice(2), false))
0x041ec4091b123a0dd424725070e047b71ba5769d6509e7664e305a8f4252901aff7257e0cbd929ec86686ee6a490b4d8a271edf0920eeffd312776041aaa30c841 = 128 = 132 - 4

# keccak256(`0x${publicKey.substring(4)}`)
0x0bffb252f01d8f757cdafcc869dae7fec0c5d4b682dba7af6a705b274424f4ce = 64 = 66-2(0x)

# .substring(26)
69dae7fec0c5d4b682dba7af6a705b274424f4ce = 40