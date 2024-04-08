# setting.yml 설정 방법<br>

### token: your_token_here<br>
플레이스쿼드 로그인 후 프로필을 클릭 후 방송 관리 탭으로 이동합니다.<br>
위젯 URL 란에서 https://playsquad.gg/broadcast?token=<TOKEN> 형식으로 된 토큰값을 token: 란에 입력합니다.<br>
※ token이 유출되지 않도록 주의 부탁드립니다.<br>

### streamer: <br>
방송을 하고 있는 방송인의 마인크래프트 닉네임을 입력합니다. ex. Angrihyung<br>

### whitelist: <br>
인게임 플레이어들 중 해당 시스템에 간섭받지 않는 플레이어들 목록입니다. (ex. 관리자들)<br>

### donation_settings:<br>
이 섹션에서는 두 가지 방법으로 key를 설정할 수 있습니다.<br>
key는 후원 단위로 10c, 100c 등 플레이스쿼드의 후원 단위 입니다.<br>

첫 번째 방법은 지정 금액 입니다.<br>
예를 들어 10c라면 10, 100c라면 100을 key로 설정합니다.<br>
이 때 key는 문자열로 설정되어야 합니다.<br>

# example
```yaml
donation_settings:
  "10":
    - todo
  "100":
    -todo
```

두 번째 방법은 범위 지정 금액입니다.<br>
예를 들어 10c ~ 100c까지는 특정 명령어들이 실행되게 설정하고 싶다면 다음과 같이 설정합니다.<br>

# example
```yaml
donation_settings:
  "10~100":
    - todo
  "101~1000":
    - todo
```

key 지정이 끝났으니 다음은 value를 지정할 시간입니다.<br>
value는 2가지씩 여러개를 설정할 수 있습니다.<br>
기본적으로 command, probability 2가지를 설정해줘야 하며 list 방식으로 여러개를 추가할 수 있습니다.<br>
command는 실행할 명령어( / 제외 )를 가리키며 console 권한으로 실행됩니다.<br>
probability는 확률입니다. 최대 1까지 설정 가능하며 100%를 의미합니다. (ex. 0.1 = 10%)<br>

다음 예시와 같이 설정해주시면 됩니다.<br>

# example
```yaml
donation_settings:
  "10":
    - command: "kill {player}"
      probability: 0.1
    - command: "give {player} diamond 1"
      probability: 0.4
    - command: "lightning {player}"
      probability: 0.5

  "11~50":
    - command: "tppos {player} 0 100 0"
      probability: 1.0
    - command: "custom command input {all_players}"
      probability: 1.0
    - command: "kill {random_player}"
      probability: 1.0
```

token 값을 제외한 다른 모든 설정은 인게임에서 관리자 권한(OP)으로 /리로드 명령어를 실행하면 즉시 로드됩니다.<br>
![image](https://github.com/AppleFE/PlaySquad/assets/78635401/39f277ec-6ecf-492a-8cd3-5a2201b40e43)<br>