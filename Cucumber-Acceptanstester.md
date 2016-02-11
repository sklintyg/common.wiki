# Installation
1. Installera [node och npm](https://nodejs.org/en/) om du inte har en node på commandline redan. (4.2.1 eller senare).
2. Gå till `webcert/test` och kör `npm install` i din terminal.
3. Följ instruktionen i `webcert/test/README.md` för att länka in testverktygen (den kommer klaga på webcert-testtools annars).


### Kör tester
 ```sh
 grunt acc
```

### Kör tester på ip20-mijö
 ```sh
 grunt acc:ip20
```

### Kör tester på ip20-mijö som är taggade med @smoke
 ```sh
 grunt acc:ip20:@smoke
```

# Test mot verifieringsmiljö

Det är möjligt att köra testerna mot verifieringsmiljön men för att få åtkomst till /services så krävs en vpn-anslutning och en ssh-tunnel.

1. Anslut med BaseFarms AnyConnect

2. Skapa en ssh-tunnel mot Webcert
 ```sh
 ssh <username>@ine-sib-app01.sth.basefarm.net -L 28080:localhost:18080
```

3. Kör tester mot ssh-tunneln
 ```sh
 grunt acc:ssh-tunnel
```

Tänk på
1. Vissa tester kräver databas-anslutning mot mysql.sm hos NMT. 
1. Statusuppdateringar måste vara TAK:ade att skickas till NMT eftersom det är där stubben ligger.



