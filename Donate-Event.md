해당 플러그인에서 제공하는 이벤트 클래스로 원하시는대로 새로운 코드를 작성하실 수도 있습니다.<br>
다음 예제와 같이 사용하시면 됩니다.<br>
※ 이 예제에서는 skript와 java plugin만 제공됩니다.

# Skript

(skript-reflect 애드온이 필요합니다.)

```python
import:
    com.chyureu.playsquad.events.PlaySquadDonationEvent

on PlaySquadDonationEvent:
    broadcast "%event.getAmount()%"
    broadcast "%event.getEventID()%"
    broadcast "%event.getGuestName()%"
    broadcast "%event.getSquadName()%"
    broadcast "%event.getClientMessage()%"
```

# Java

```java

import com.chyureu.playsquad.events.PlaySquadDonationEvent;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

@EventHandler
public void onDonate(PlaySquadDonationEvent event) {
        System.out.println("Amount: " + event.getAmount());
        System.out.println("EventID: " + event.getEventID());
        System.out.println("GuestName: " + event.getGuestName());
        System.out.println("SquadName: " + event.getSquadName());
        System.out.println("clientMessage: " + event.getClientMessage());
    }
```