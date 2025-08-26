<h1 align="center">MQTT Pi with EC2</h1>

## Overview

This guide walks you through setting up an MQTT broker on an EC2 Windows Server instance and connecting to it from a Raspberry Pi.

---

## 🖥️ Setup on EC2 (Windows Server x64)

### 1. Configure Security Group (Inbound Rules)

* Go to **EC2 Console** → **Security Groups**
* Select your security group (e.g., `sg-0251d2d760610ff38`)
* Click **Edit inbound rules**
* Add a new rule:

  * **Type**: Custom TCP
  * **Port range**: `1883`
  * **Source**: Anywhere (0.0.0.0/0)

---

### 2. Install Mosquitto MQTT Broker

* Connect to your EC2 instance via Remote Desktop
* Download Mosquitto from the official site: [https://mosquitto.org/download/](https://mosquitto.org/download/)
* Run the installer and complete the installation

---

### 3. Configure Mosquitto

* Open the Mosquitto config file:

  ```sh
  notepad "C:\Program Files\mosquitto\mosquitto.conf"
  ```
* Add the following lines at the end of the file:

  ```conf
  listener 1883
  allow_anonymous true
  ```
* Save and close the file

---

### 4. Verify Port Listening

* Open Command Prompt and run:

  ```sh
  netstat -aon | findstr :1883
  ```
* You should see a line with `0.0.0.0:1883` — this indicates the broker is listening.

---

### 5. Allow MQTT Port in Windows Firewall

* Open **Windows Defender Firewall with Advanced Security**
* Go to **Inbound Rules** → **New Rule**

  * **Rule Type**: Port
  * **Protocol**: TCP
  * **Port**: 1883
  * **Action**: Allow the connection
  * **Profile**: Domain, Private, Public (select all)
  * **Name**: `MQTT 1883`

---

### 6. Start Mosquitto and Listen for Messages

* Restart the Mosquitto service:

  ```sh
  net stop mosquitto
  net start mosquitto
  ```
* Open **new** PowerShell and run:

  ```sh
  cd "C:\Program Files\mosquitto"
  .\mosquitto_sub.exe -h localhost -t test/topic -v
  ```

---

## 🍓 Setup on Raspberry Pi

### 1. Install MQTT Client

```sh
sudo apt update
sudo apt install mosquitto-clients telnet
```

---

### 2. Test Connection to EC2 Broker

```sh
telnet <your-ec2-public-ip> 1883
```

If the connection opens, the broker is reachable.

---

### 3. Publish a Message to EC2 Broker

```sh
mosquitto_pub -h <your-ec2-public-ip> -t test/topic -m "Hello again from Pi"
```

You should see the message appear in the EC2 PowerShell window listening on the topic.


