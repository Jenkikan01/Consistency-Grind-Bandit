# Networking Fundamentals — The OSI Model & Data Link Layer (with Wireshark)

> Reconstructed from handwritten/screenshot notes (Xiaomi Notes app) and a Wireshark packet capture. The source page is shown below; **Figure 1** is the clearest capture and contains the full OSI 7-layer diagram.

## Reference Image — the original notes page

![Original notes page — full OSI 7-layer model with Data Link Layer detail and a Wireshark capture](images/osi-model-full.jpg)

**Figure 1.** Complete notes page: the OSI model (top), a deep-dive on the Data Link Layer (middle), and a live Wireshark capture (bottom). This is the primary reference image.

> The same page was captured a few more times for clarity. They show the identical content from slightly different angles/scroll positions:
>
> - ![Notes page — Wireshark detail](images/osi-notes-wireshark.jpg) **Figure 2.** Notes page emphasizing the Wireshark dissector view.
> - ![Notes page — layer callouts](images/osi-notes-layers.jpg) **Figure 3.** Notes page with Layer 2/3/4 callouts visible.
> - ![Notes page — capture & encapsulation](images/osi-notes-capture.jpg) **Figure 4.** Notes page showing the packet capture and the encapsulation stack (Frame → IP → TCP → Electrical Signal).

---

## 1. The OSI Model (Open Systems Interconnection)

The OSI model is a conceptual framework that standardizes how different networking systems communicate. It has **seven layers**, from the application down to the physical medium.

| # | Layer            | What it does (from the notes)                                  |
|---|------------------|----------------------------------------------------------------|
| 7 | Application      | The interface where applications access network services.      |
| 6 | Presentation     | **Encryption / Decryption**; data translation and formatting. |
| 5 | Session          | **Tunneling techniques**; establishing and terminating connections *between devices*. |
| 4 | Transport        | **TCP or UDP is involved** — segmentation and reassembly of data packets. |
| 3 | Network          | **Packet forwarding, routing, routes** — moving packets across networks. |
| 2 | Data Link        | **Switching, Physical Address, Media Access Control**; governs how data is transmitted over a particular medium. |
| 1 | Physical         | **Fiber, cables, logical cable, "upper wires" (wireless)**; the physical or wireless medium and the signal (cables, fiber, signals). |

**Key takeaway from the notes:** each layer has its own *language* (protocol data unit) and its own *addressing* scheme. As data travels down the stack it is **encapsulated** — wrapped in a Frame (L2) → Packet (L3) → Segment/Datagram (L4) — and on the wire it becomes an **electrical signal** (or light/radio).

---

## 2. The Data Link Layer (Layer 2) — deep dive

The notes spend the most detail here, because this is where local communication actually happens.

- **Basic network language = Frame** — the unit of data at this layer is the **frame**, which wraps the upper-layer packet for the physical medium.
- **Foundation of communication at the data link layer = MAC Address** — devices on a local network are identified by their **MAC (Media Access Control) address**.
- **Data Link Control sublayer (LLC)** — the data link layer is split into sublayers; the **Logical Link Control (LLC)** sits above MAC and handles framing, flow control, and error checking.
- **Extended Unique Identifier** — a MAC address is an **EUI-48**: **48 bits** long, written as six groups of two **hexadecimal** digits (e.g. `00:21:70:6f:06:f2`). Its global uniqueness identifies one specific network interface. (EUI-64 is the 64-bit variant used in IPv6.)
- **Associated with network cards** — MAC addresses live *on the hardware*; they are burned into the network interface card (NIC).

### Network adapters

- **Ethernet adapter** — at the data link layer the adapter's address is the **MAC address**, also called the **Hardware Address** of the device.
- **Wireless adapters** — the same idea: the **control address on the adapter card** is its MAC address. Wired and wireless interfaces each carry their own MAC.

> In Wireshark, these entities appear under the **DLC (data-link / dissector)** section when you inspect a captured frame.

---

## 3. The Layers Above

### Switching — Layer 2

- **Switching Layer = Layer 2** — network **switches** forward traffic based on MAC addresses at the data link layer.
- **MAC Address = Layer 2** — the addressing used by switches.

### Network Layer — Layer 3 (IP)

- **IP = Layer 3** — the Internet Protocol handles addressing and routing between networks.
- **Forward traffic = Router** — **routers** operate at Layer 3, moving packets between different networks.
- **Fragment frames (MTU) = Packet Layer** — when a packet exceeds the **MTU (Maximum Transmission Unit)** of a link, the network layer **fragments** it into smaller packets for delivery.
- The unit of data here is the **packet**.

### Transport Layer — Layer 4

- **TCP (Transmission Control Protocol)** — connection-oriented, reliable delivery. Its protocol data unit is the **TCP Segment**.
- **UDP (User Datagram Protocol)** — connectionless, lightweight delivery. Its protocol data unit is the **UDP Datagram**.
- **Communication management between point A and B** — the transport layer manages end-to-end communication between two endpoints, including **control protocols** and **tunneling protocols** (which also appear at the Session layer in the OSI diagram above).

---

## 4. Wireshark Capture Example

The notes include a live capture that ties the theory together. A local machine exchanges encrypted web traffic, illustrating the full encapsulation stack.

### What the capture shows

- **Columns:** Time, Source, Destination, Protocol, Info.
- **Frames inspected:** Frame 88, Ethernet, Internet (IP), TCP — e.g. `https > mail.google.com`.
- **Encapsulation stack (from the notes):** `Electrical Signal → Frame → IP encapsulation → TCP encapsulation`, mapped to **Layer 2 / Layer 3 / Layer 4**.

### The layers in the dissection

- **Frame (Ethernet II)** — the data-link frame, including the MAC addresses (Source / Destination).
- **Network Layer (IP)** — source and destination IP addresses; packet forwarding/routing happens here.
- **Transport Layer (TCP)** — source/destination ports (e.g. `443`/https), sequence and acknowledgement numbers, segment length.
- **Application Layer** — the encrypted payload (TLS/HTTPS `Application Data`).

This single capture demonstrates the full stack in action:

```
Electrical Signal
   → Frame (Ethernet II + MAC)      [Layer 2]
   → IP                             [Layer 3]
   → TCP                            [Layer 4]
   → TLS / Application Data         [Layers 5–7]
```

---

## Quick Reference

| Layer | Name            | PDU / Term        | Addressing      | Device        |
|-------|-----------------|-------------------|-----------------|---------------|
| 7     | Application     | (messages)        | —               | —             |
| 6     | Presentation    | (encryption)      | —               | —             |
| 5     | Session         | (sessions/tunnels)| —              | —             |
| 4     | Transport       | Segment / Datagram| Port            | —             |
| 3     | Network (IP)    | Packet            | IP Address      | Router        |
| 2     | Data Link       | Frame             | MAC Address     | Switch / NIC  |
| 1     | Physical        | Signal (bits)     | —               | Cable / medium|

- **MAC address** = 48-bit, hexadecimal, globally unique, burned into the NIC.
- **Switching** happens at Layer 2 (by MAC); **routing** happens at Layer 3 (by IP).
- **MTU** governs when IP **fragments** packets.
- **TCP** = reliable segments; **UDP** = fast datagrams.
- Data is **encapsulated** as it descends the stack and becomes an **electrical/optical/radio signal** on the wire.
