이 플러그인은 기본적으로 custom command를 생성하는 script 기능을 제공하지 않습니다.<br>
대신 skript, trigger, cmi 등 여러 스크립팅을 지원하는 상용 플러그인을 사용하여 custom command를 제작하여 사용할 수 있습니다.<br>
혹은 plugin을 직접 제작하셔도 동일하게 적용됩니다.<br>

커맨드 제작 예시<br>

# skript

```python
command /example_command [<string>]:
    trigger:
        set {_player} to arg 1 parsed as player
        if {_player} is not set:
            stop
        broadcast "Target Streamer's name is %{_player}%!"
        stop
```

# trigger

```
제가 트리거는 사용해본 적이 없어서 예시를 작성하지 못했습니다.
혹시 예제를 제공해주실 수 있으신 분은 따로 디엠 부탁드립니다.
```

# cmi (유료 플러그인)

```yaml
CustomAlias:
  야간투시:
    Cmds:
    - asconsole! effect [playername] 16 999999 1
    - msg! [playername] &f[ &6System &f] {#D195FF}&l야간투시&f&l가 &l적용되었습니다
```

# Java (플러그인)

```java
public class ExampleCommandClass implements CommandExecutor {

    @Override
    public boolean onCommand(CommandSender sender, Command command, String s, String[] args) {
        Player player = (Player) sender;
        Bukkit.broadcastMessage("Test Command!");
        return false;
    }
}
```

위 예시와 같이 커맨드를 만드셨거나 기존 다른 명령어를 다음과 같이 settings.yml 파일에 세팅해주시면 됩니다.

# settings.yml

```yaml
donation_settings:
  "10":
    - command: "example_command {player}"
      probability: 0.5
    - command: "야간투시 {player}"
      probability: 0.5

  "11~50":
    - command: "example_command {player}"
      probability: 0.5
    - command: "야간투시 {player}"
      probability: 0.5
```