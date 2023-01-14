This page show how it works the `solo mode` used in this plugin.

- code available at `/solo-mode-service/`

# How it works
Some **Windows Firewall** rules are added to prevent _p2p_ connections and block the matchmaking.

![image](https://user-images.githubusercontent.com/6225939/212492079-679ca131-f81e-43a7-b589-8acd61bd3762.png)

This way the matchmaking will not *find* anyone and will start the activity some seconds after.

## Activities
- ✅ Strikes
- ✅ Nightfall
- ✅ World Exploration
- ✅ Any seasonal activity

⚠️ This **not works** for activities where the matchmaking is **required** like Crucible or Gambit. ⚠️


## enable commands
> These commands below should be executed as administrator user.
```cmd
netsh advfirewall firewall add rule name=stream-deck-destiny-solo dir=IN action=block protocol=TCP remoteport=27000-27200,3097
netsh advfirewall firewall add rule name=stream-deck-destiny-solo dir=OUT action=block protocol=TCP remoteport=27000-27200,3097
netsh advfirewall firewall add rule name=stream-deck-destiny-solo dir=IN action=block protocol=UDP remoteport=27000-27200,3097
netsh advfirewall firewall add rule name=stream-deck-destiny-solo dir=OUT action=block protocol=UDP remoteport=27000-27200,3097
```

## disable commands
```cmd
netsh advfirewall firewall delete rule name=stream-deck-destiny-solo
```

# Destiny Solo Enabler (`service`)
To speed up the operation of toggling the `solo-mode` status the above commands are managed by a] Windows service that is invoked by the Stream Deck plugin.

![image](https://user-images.githubusercontent.com/6225939/212492006-f860cf66-df93-4da3-9f82-c19f37b7759f.png)

