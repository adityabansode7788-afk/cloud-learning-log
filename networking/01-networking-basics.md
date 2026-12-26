# Networking basics

Cloud computing runs on networks, so this is where my cloud journey starts. These are my notes on what a network is, how the internet works, the types of networks, and the devices that connect them.

**Learnt:** December 2026

---

## 1. What is a network?

A **network** is two or more devices connected so they can share data and resources, such as files, printers and an internet connection.

Every network has three parts:

- **Devices (nodes):** laptops, phones, servers, printers.
- **A connection (medium):** cables, such as Ethernet or fibre, or wireless, such as Wi-Fi or Bluetooth.
- **Rules (protocols):** agreed rules for sending and receiving data. The main set is called TCP/IP.

**Example:** your laptop, phone and smart TV on the same home Wi-Fi form a network.

## 2. What is the internet?

The **internet** is a network of networks: millions of networks around the world connected together, all following the same rules (TCP/IP).

- Your home network connects to an **ISP** (Internet Service Provider), the company you pay for broadband or mobile data.
- ISPs connect to each other and to bigger networks, linked by fibre-optic cables, including cables under the sea.
- Every device on the internet is identified by an **IP address**, a bit like a postal address for data.

**Internet vs web:** the internet is the network itself. The **World Wide Web** (the websites you open in a browser) is just one service that runs on it. Email, video calls and online games also use the internet.

## 3. Types of networks

Networks are grouped by how much area they cover.

| Type | Full form | Area covered | Example |
|---|---|---|---|
| **PAN** | Personal Area Network | Around one person, up to about 10 m | A phone connected to Bluetooth earbuds or a smartwatch |
| **LAN** | Local Area Network | One home, office or building | Your home Wi-Fi, a college computer lab |
| **MAN** | Metropolitan Area Network | A town or city | A network linking a city's colleges or government offices |
| **WAN** | Wide Area Network | Countries and continents | A bank linking its branches across the country; the internet is the biggest WAN |

Going from PAN to WAN, the area grows, and so do the cost and complexity. LANs are usually the fastest and are owned by one person or organisation. WANs usually run over lines rented from telecom companies.

> **Also good to know:** a **WLAN** is a wireless LAN (Wi-Fi). A **CAN** (Campus Area Network) connects several buildings on one campus.

## 4. Networking devices

| Device | What it does | Where you see it |
|---|---|---|
| **NIC** (network interface card) | The part inside a device that connects it to a network. Each one has a unique **MAC address**. | Every laptop and phone (the Wi-Fi chip or Ethernet port) |
| **Hub** | Connects devices in a LAN, but sends every message to every device | Old networks; switches have replaced hubs |
| **Switch** | Connects devices in a LAN and sends each message only to the device it's meant for, using MAC addresses | Offices, college labs |
| **Router** | Connects different networks and chooses the path data takes, using IP addresses | Your Wi-Fi router connects your home network to your ISP |
| **Modem** | Converts signals between your ISP's line (fibre, cable or phone line) and your network | The box your ISP gives you; often built into the router |
| **Access point** | Lets wireless devices join a wired network over Wi-Fi | Wi-Fi units on the ceilings of colleges and offices |
| **Repeater** | Boosts a weak signal so it travels further | Wi-Fi range extenders |
| **Bridge** | Joins two parts of a LAN into one network | Linking two sections of an office network |
| **Gateway** | Connects networks that use different protocols; the "exit door" of a network | Your router is the *default gateway* of your home network |
| **Firewall** | Allows or blocks traffic based on rules | Built into routers and Windows; *security groups* in AWS |

### Hub vs switch vs router

- **Hub:** shouts every message to everyone in the room.
- **Switch:** hands each message to the right person in the room, using MAC addresses.
- **Router:** carries messages between rooms (between networks), using IP addresses.

## 5. How it all fits together at home

A home "Wi-Fi router" is really several devices in one box: a router, a switch, an access point and a firewall, and often a modem too.

```mermaid
flowchart LR
    Phone -->|"Wi-Fi"| Router
    Laptop -->|"Wi-Fi"| Router
    PC -->|"Ethernet cable"| Router
    Router["Home Wi-Fi router<br/>router + switch + access point + firewall"] --> Modem
    Modem --> ISP["ISP"]
    ISP --> Internet(("Internet"))
```

## 6. Why this matters for cloud

The same ideas appear in AWS under new names:

| Networking idea | In AWS |
|---|---|
| Your own private network (LAN) | **VPC** (Virtual Private Cloud) |
| Smaller parts of that network | **Subnets** |
| Router | The VPC's built-in router, controlled by **route tables** |
| The connection out to the internet | **Internet gateway** |
| Firewall | **Security groups** and **network ACLs** |

## 7. Quick revision

1. What's the difference between the internet and the web?
2. A phone connected to a smartwatch: PAN, LAN, MAN or WAN?
3. What's the difference between a hub and a switch?
4. Which device connects your home network to the internet?
5. Is the internet a LAN, MAN or WAN?

<details>
<summary>Answers</summary>

1. The internet is the global network; the web is one service (websites) that runs on it.
2. PAN.
3. A hub sends every message to all devices; a switch sends it only to the device it's meant for, using MAC addresses.
4. The router (together with the modem), which connects you to your ISP.
5. A WAN: the largest one in the world.

</details>
