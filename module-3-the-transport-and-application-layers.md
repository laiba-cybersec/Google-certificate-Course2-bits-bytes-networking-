## Course 2:The Bits and Bytes Computer Networking
# Module 3: The Transport and Application Layers

- **Course:** Google IT Support Professional Certificate — Course 2 ([The Bits and Bytes of Computer Networking]
- **Core Topics:** Transport Layer (TCP/UDP, ports, flags, handshake, socket states, firewalls), Application Layer (protocols, OSI session layer, five-layer encapsulation/routing), and Module Review (data integrity with TCP, challenges).
- **Status:** Completed (Submitted Dec 29, 2026 — **100%** passed)

---

## 1. The Transport Layer

- **Grade:** **100%** ([Test your knowledge: The Transport Layer]
- **What I Learned:** Multiplexing and demultiplexing via 16-bit ports, TCP vs. UDP, TCP control flags (`SYN`, `ACK`, `PSH`), the three-way handshake, TCP socket states (`ESTABLISHED`), connection-oriented vs. connectionless protocols, system vs. ephemeral ports, and firewall basics.
- **Solved Key:**
  - Port-based routing directs incoming traffic to the listening service on a host.
  - TCP provides reliable, ordered, connection-oriented delivery; UDP provides low-overhead, connectionless delivery.
  - Ephemeral ports are dynamically assigned for client-side/outbound connections.
- **Screenshot:**
<img width="1366" height="768" alt="Screenshot (192)" src="https://github.com/user-attachments/assets/c62f10ad-bb50-420a-9cda-d4a0e77e6c08" />


---

## 2. The Application Layer

- **Grade:** **80%** ([Test your knowledge: The Application Layer]
- **What I Learned:** Application-layer protocols, session management in the OSI model, and how all five layers work together (encapsulation, ARP, MAC/IP routing, checksums, and TTL decrementing).
- **Solved Key:**
  - Application layer enables human/software-readable communication over the network.
  - OSI session layer manages dialogues/sessions between applications and the transport layer.
  - Payload holds the upper-layer data inside each encapsulated unit.
- **Screenshot:**
  <img width="1366" height="768" alt="Screenshot (193)" src="https://github.com/user-attachments/assets/853103e7-8782-42dd-a488-b15bc96e88bc" />


---

## 3. Module Review

- **Coach Dialogue:** **Completed** ([Coach dialogue: Explore data integrity with TCP] — Explained TCP's role, `ACK` flag confirmation, and sequence-number/timeout retransmission.
**Screenshort:**
!<img width="1366" height="768" alt="Screenshot (218)" src="https://github.com/user-attachments/assets/e3c87336-64a9-45b3-a09f-28ee23150a10" />

- - **Study Guide Challenge:** **100%** ([Module 3 challenge: The Transport and Application Layer]
  - Solved Key (1–15): `1-A` (demultiplexing), `2-C` (Data offset), `3-A` (Acknowledgement number), `4-D` (three-way handshake), `5-A` (ESTABLISHED), `6-B` (discard on IP checksum mismatch), `7-D` (Sequence numbers), `8-D` (session layer), `9-B` (SYN), `10-C` (PSH), `11-A` (payload), `12-A` (application), `13-C` (ephemeral), `14-C` (Sequential), `15-A` (Sequence number).
**Screenshort:**
<img width="1366" height="768" alt="Screenshot (194)" src="https://github.com/user-attachments/assets/05d0ebcc-a648-49a4-b9ff-881a8cb295b7" />

- **Five-Layer Network Model Challenge:** **100%** ([Module 3 challenge: The Five-Layer Network Model]
  - Solved Key: `10.1.1.205` on Network A (`10.1.1.0/24`); Router Y ARP lookup for next-hop MAC; IP datagram payload = TCP segment; frame to Router Z uses Router Z's MAC; Router Z strips Ethernet frame & verifies IP checksum; TTL `64 -> 62`; FTP port `21` with source port `21086`; IPv4 header length `20`; Physical layer modulation sends `1`s and `0`s.
- **Screenshot:**
<img width="1366" height="768" alt="Screenshot (195)" src="https://github.com/user-attachments/assets/51be24ae-89fd-4168-a787-f514626105d9" />

---

## Next: [Module 4 — Networking Services](module-4-networking-services.md)

