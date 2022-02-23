# **개발 및 배포 과정**

```
TestRPC -> TestNet -> MainNet
```

- TestRPC : "   "를 사용해 로컬 환경에서 개발 진행
- TestNet : 개발 완료 후 MainNet과 동일한 환경에서 테스트
- MainNet : 실제 서비스에 사용할 수 있도록 배포

## [Step 1] TestRPC 네트워크

## [Step 2] TestNet 네트워크 
1. TestNet BSC Network 추가
> 1. TestNet 연결
```
테스트넷(ChainID 0x61, 십진수 97)
BSC RPC 종점:
https://data-seed-prebsc-1-s1.binance.org:8545/
https://data-seed-prebsc-2-s1.binance.org:8545/
https://data-seed-prebsc-1-s2.binance.org:8545/
https://data-seed-prebsc-2-s2.binance.org:8545/
https://data-seed-prebsc-1-s3.binance.org:8545/
https://data-seed-prebsc-2-s3.binance.org:8545/
```
```
- 속도 제한
테스트넷과 메인넷에서 BSC 엔드포인트의 속도 제한은 10K/5min입니다.

- RPC 수집기
BSCrpc.com - 속도 제한 없음, 프로젝트당 일일 100만/요청
```
```
참고 URL
https://docs.binance.org/smart-chain/developer/rpc.html
```
![image](https://user-images.githubusercontent.com/2437078/155367494-6a7689a5-6665-47b8-9d4c-05c9ba312467.png)


> 2. TestNet Token 요청
```
개인 지갑 주소 기입 후 1BNB 제공 (1분에 한 번만 청구 가능)
https://testnet.binance.org/faucet-smart
```
> 3. JSON-RPC methods
```
참고 URL
https://documenter.getpostman.com/view/4117254/ethereum-json-rpc/RVu7CT5J?version=latest
```
 
2. BEP20 토큰 추가
> 1. Remix IDE
> - file create → BEP20Token template 활용
> - 아래 생성자 MNFT 토큰으로 변경
```
  constructor() public {
    _name = "MetaNFT";
    _symbol = "MNFT";
    _decimals = 9;
    _totalSupply = 100000000;
    _balances[msg.sender] = _totalSupply;

    emit Transfer(address(0), msg.sender, _totalSupply);
  }
```
> - 과정 : 솔리디티 코드 → 컴파일(EVM, BSC는 호환) → 바이트코드 → opcode → 배포
```
# Solidity는 튜링 완전 언어

# SOLIDITY COMPILER
LANGUAGE : Solidity
COMPILER CONFIGURATION : Auto compile, Enable optimization option select

# DEPLOY & RUN TRANSACTIONS
ENVIRONMENT : Injected Web3
ACCOUNT : MetaMask wallet connect
CONTRACT : *.sol 의 파일 선택

1. 토큰 계약 선택 컴파일
2. 컴파일된 계약 배포
3. 계약에 대한 Gas Fee를 조정한 다음 배포 계약 확인
4. 블록 탐색기에서 새로운 계약 생성 트랜잭션이 있는 것 확인
```
> 2.
![image](https://user-images.githubusercontent.com/2437078/155359259-b4ccd955-4cf2-4b9a-a867-3333f671bdd5.png)

![image](https://user-images.githubusercontent.com/2437078/155367814-269467e4-4ed1-45c3-bac7-b470a384767c.png)

## [Step 3] MainNet 네트워크
