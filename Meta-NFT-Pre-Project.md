# **개발 및 배포 과정**

```
TestRPC -> TestNet -> MainNet
```

- TestRPC : "   "를 사용해 로컬 환경에서 개발 진행
- TestNet : 개발 완료 후 MainNet과 동일한 환경에서 테스트
- MainNet : 실제 서비스에 사용할 수 있도록 배포

## TestRPC 네트워크

## TestNet 네트워크 
1. TestNet BSC Network 추가
> 1.
> 2.
> 3.
 
2. Smart Contract Token 추가
> 1) Remix IDE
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

![image](https://user-images.githubusercontent.com/2437078/155359259-b4ccd955-4cf2-4b9a-a867-3333f671bdd5.png)

## MainNet 네트워크
