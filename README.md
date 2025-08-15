# How to Create a Minecraft Server on CodeSandbox

This guide will walk you through setting up a Minecraft server on **CodeSandbox**.

---

## 1. Create a New Project Folder
First, create and open a directory for your server files:
```bash
mkdir mc
cd mc
```

---

## 2. Upload or Download the Server JAR
- Place your Minecraft `server.jar` file inside the `mc` folder.
- Make sure you have the correct version for the server you want to run.

---

## 3. Run the Server
Choose the amount of RAM you want to allocate, then run one of the following commands:

### 2GB RAM
```bash
java -Xmx2048M -Xms2048M -jar server.jar nogui
```

### 4GB RAM
```bash
java -Xmx4096M -Xms4096M -jar server.jar nogui
```

### 6GB RAM
```bash
java -Xmx6144M -Xms6144M -jar server.jar nogui
```

### 8GB RAM
```bash
java -Xmx8196M -Xms8196M -jar server.jar nogui
```

> **Tip:** Use the command that matches your CodeSandbox memory allocation.

---

## 4. Accept the EULA
When you first run the server, it will stop and create an `eula.txt` file.  
Open it and set:
```txt
eula=true
```

Then run the server command again.

---

## 5. Connect to Your Server
Since CodeSandbox doesn't expose a direct IP for Minecraft, you can use **Playit** to get a public IP address.

### Install Playit
Follow instructions at: [https://playit.gg](https://playit.gg)

### Run Playit Tunnel
```bash
playit
```

Copy the IP/hostname given by Playit, then share it with your friends.

---

## Final Note
For your server IP, **use the Playit plugin/tunnel** to make it accessible online!
