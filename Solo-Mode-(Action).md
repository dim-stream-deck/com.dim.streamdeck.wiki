This page show how it works the `solo mode` used in this plugin.

# Source Code
The 3 executables are built from a rust code  (available at [`/solo-mode/`](https://github.com/dim-stream-deck/com.dim.streamdeck/tree/main/solo-mode)). There is a service, an installer and uninstaller.

# How it works
Some **Windows Firewall** rules are added to prevent _p2p_ connections and block matchmaking.

![image](https://user-images.githubusercontent.com/6225939/212492079-679ca131-f81e-43a7-b589-8acd61bd3762.png)

This way the matchmaking will not *find* anyone and will start the activity some seconds after.

## Activities
- ✅ Strikes
- ✅ Nightfalls
- ✅ World Exploration
- ✅ Any seasonal activity

⚠️ This **not work** for activities where matchmaking is **required** like Crucible or Gambit. ⚠️


## Enable commands
> These commands below should be executed as administrator.
```cmd
netsh advfirewall firewall add rule name=stream-deck-destiny-solo dir=IN action=block protocol=TCP remoteport=27000-27200,3097
netsh advfirewall firewall add rule name=stream-deck-destiny-solo dir=OUT action=block protocol=TCP remoteport=27000-27200,3097
netsh advfirewall firewall add rule name=stream-deck-destiny-solo dir=IN action=block protocol=UDP remoteport=27000-27200,3097
netsh advfirewall firewall add rule name=stream-deck-destiny-solo dir=OUT action=block protocol=UDP remoteport=27000-27200,3097
```

## Disable commands
```cmd
netsh advfirewall firewall delete rule name=stream-deck-destiny-solo
```

# Windows Service
To speed up the operation of toggling the `block` the above commands are managed by a Windows service that is invoked by the Stream Deck plugin.

![image](https://user-images.githubusercontent.com/6225939/212495805-30b72a42-b21b-4435-9715-10d819259f02.png)

You can manage the service installation from Windows Services or directly from the action settings

| ![image](https://github.com/dim-stream-deck/com.dim.streamdeck/assets/6225939/af570beb-2753-4fbd-ad26-bf9b78faa126) | ![image](https://github.com/dim-stream-deck/com.dim.streamdeck/assets/6225939/8e765aa0-935e-4f6a-84bd-401334745892) |
|---|---|






