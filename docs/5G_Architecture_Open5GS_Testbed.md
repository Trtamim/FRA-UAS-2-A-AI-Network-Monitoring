# 5G Architecture in the Mobile Computing Testbed (Open5GS · UERANSIM · PacketRusher)

**Project:** FRA-UAS 2-A AI Network Monitoring (Mobile Computing, WS 2026/27)
**Topic:** 5G architecture (UE, gNB, AMF, SMF, UPF, NRF, AUSF, UDM) and interfaces N1/N2/N3/N4/N6, mapped to the project's Docker-based 5G lab

> **Note on sources.** The generic 5G description follows 3GPP TS 23.501 / 23.502 / 33.501 / 38.413 / 29.244. The testbed description is based on the project template README (installation, Docker Compose scenarios, Wireshark filter, subscriber provisioning). Items marked **(default)** are standard Open5GS/UERANSIM defaults; please verify them against the files in `configs/` and `compose-files/` of the repository before quoting them in a report.

---

## 1. What the testbed is

The template builds a complete, software-only 5G Standalone (SA) network on one machine:

| 5G element | Software in the testbed | Role |
|-----------|------------------------|------|
| 5G Core (5GC) | **Open5GS** (containers started by Docker Compose) | AMF, SMF, UPF, NRF, AUSF, UDM, UDR, PCF, NSSF, ... |
| gNB + UE (simulated RAN) | **UERANSIM** | Simulated gNB and UE(s) |
| gNB + UE (load/attack-style generator) | **PacketRusher** (needs the `gtp5g` kernel module) | Simulates many UEs and gNBs, produces signaling and data traffic |
| Subscriber database | **MongoDB** (+ Open5GS **WebUI** on port 9999) | Stores IMSI, K, OPc, slice/DNN subscription |
| Observation | **Wireshark** (interface `any`) | Capture and analysis of all interfaces |
| Orchestration | **Docker + Docker Compose** | Starts each NF as a container on a bridge network |

The goal of the lab is to **see the 5G architecture working in practice**: every interface discussed in this document can be captured and decoded in Wireshark.

```
        ┌───────────────────────── Docker host (Ubuntu 26.04 VM) ─────────────────────────┐
        │                                                                                  │
        │  ┌──────────────┐  N2 (NGAP/SCTP)   ┌─────────────────────────────────────────┐  │
        │  │ UERANSIM     │──────────────────►│              Open5GS 5GC                │  │
        │  │  nr-gnb      │                   │  AMF ─ SMF ─ UPF ─ NRF ─ AUSF ─ UDM ... │  │
        │  │  nr-ue       │  N3 (GTP-U/UDP)   │                              │          │  │
        │  │  (or         │──────────────────►│  UPF ──N6──► Internet (NAT)  │          │  │
        │  │  PacketRusher)│                  │                              ▼          │  │
        │  └──────────────┘                   │                          MongoDB (UDR)  │  │
        │                                     └─────────────────────────────────────────┘  │
        │            Wireshark (interface "any") observes all of the above                 │
        └──────────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. 5G System overview

The **5G System (5GS)** = **UE** + **NG-RAN** (gNB) + **5G Core (5GC)**.

Design principles of the 5GC:

1. **Service-Based Architecture (SBA):** control-plane NFs talk to each other through HTTP/2 + JSON APIs (SBI), e.g. `Nsmf`, `Namf`, `Nudm`.
2. **Control/User Plane Separation (CUPS):** SMF (control) is separate from UPF (user plane).
3. **Separation of mobility and session management:** AMF handles mobility, SMF handles PDU sessions.
4. **Cloud-native NFs:** each NF is an independent process/container, which is exactly how Open5GS is deployed here.

### 2.1 Control plane vs. user plane

| Plane | NFs | Testbed observation |
|-------|-----|---------------------|
| Control plane | AMF, SMF, NRF, AUSF, UDM, UDR, PCF, NSSF | HTTP/2 (SBI), NGAP, NAS, PFCP in Wireshark |
| User plane | gNB, UPF | GTP-U between gNB and UPF; IP towards the Internet |

---

## 3. Network functions

### 3.1 UE (User Equipment)

- Device + USIM holding **SUPI/IMSI**, key **K**, operator key **OPc**, AMF field.
- Speaks **NAS** to the AMF (5GMM = mobility, 5GSM = sessions) and **RRC/NR** to the gNB.
- Creates the **SUCI** (concealed SUPI), performs 5G-AKA, and requests **PDU sessions**.
- **In the testbed:** `nr-ue` from UERANSIM or the UEs created by PacketRusher. Their credentials are in the UE config (e.g. `configs/basic/packetrusher/packetrusher.yaml`) and **must match** the subscriber stored in the core database (IMSI, K, OPc, DNN, slice).

### 3.2 gNB (5G base station)

- Terminates the NR radio interface (Uu), schedules radio resources, applies radio security.
- Selects an AMF and **relays NAS messages** to it (the gNB does not interpret NAS).
- Maintains **N2** (control, NGAP) with the AMF and **N3** (user data, GTP-U) with the UPF.
- Maps QoS Flows (QFI) to radio bearers.
- **In the testbed:** `nr-gnb` (UERANSIM) or the gNB part of PacketRusher. It connects to the AMF's NGAP address using SCTP, which is why **WSL is not supported** (known SCTP issues, see README).

### 3.3 AMF (Access and Mobility Management Function)

- Termination of **N1 (NAS)** and **N2 (NGAP)**.
- Registration, de-registration, connection management (CM-IDLE/CONNECTED), paging, mobility/registration areas.
- **SEAF:** security anchor, triggers authentication via AUSF, derives K_AMF, protects NAS.
- Selects the SMF (via NRF) and relays 5GSM messages to it (N11).
- Interfaces: N1, N2, N8 (UDM), N11 (SMF), N12 (AUSF), N14 (AMF), N15 (PCF), N22 (NSSF).

### 3.4 SMF (Session Management Function)

- Creates, modifies and releases **PDU Sessions**.
- Allocates the **UE IP address**.
- Selects the UPF and controls it over **N4 (PFCP)** with PDR/FAR/QER/URR rules.
- Applies policy from the PCF (N7) and subscription data from the UDM (N10).
- Provides QoS profile and tunnel information to the gNB (via AMF/N2) and QoS rules to the UE (via NAS).

### 3.5 UPF (User Plane Function)

- Forwards user packets between **N3** (gNB side, GTP-U) and **N6** (data network).
- Anchors the PDU session (UE IP address), enforces QoS, counts usage, buffers downlink data for idle UEs.
- Programmed by the SMF over N4.
- **In the testbed:** the Open5GS UPF creates a TUN device for the UE subnet and routes/NATs traffic to the outside, which is what allows a `ping` from the UE to appear as GTP traffic in Wireshark. (Subnet and interface name: check the Open5GS config; **default** UE pool is `10.45.0.0/16` with interface `ogstun`.)

### 3.6 NRF (Network Repository Function)

- Registry of all NF instances: each NF **registers its profile** (type, address, services, supported slices/DNNs) at start-up.
- **Discovery:** a consumer NF (e.g. AMF) asks the NRF for a producer (e.g. SMF for DNN `internet`, S-NSSAI SST 1).
- **OAuth2** authorization server for NF-to-NF access (if enabled).
- Newer Open5GS versions may additionally use an **SCP** (Service Communication Proxy) for indirect communication.
- **In the testbed:** at start-up, the burst of HTTP/2 `PUT /nnrf-nfm/v1/nf-instances/...` requests in Wireshark is the NFs registering with the NRF.

### 3.7 AUSF (Authentication Server Function)

- Performs primary authentication on behalf of the home network (**5G-AKA** or EAP-AKA').
- Gets authentication vectors from the UDM, verifies the UE response (RES\*), returns **K_SEAF** to the AMF.
- Interfaces: N12 (AMF), N13 (UDM).

### 3.8 UDM (Unified Data Management) and UDR

- **UDM:** de-conceals SUCI → SUPI (SIDF), generates authentication vectors (ARPF), serves subscription data (allowed slices, DNNs, AMBR), tracks which AMF/SMF serves the UE.
- **UDR:** the database back-end; in Open5GS it is backed by **MongoDB**. Subscribers added through the **WebUI (port 9999)** or `open5gs-dbctl` end up here.
- A mismatch between the subscriber in MongoDB and the UE configuration is the most common reason for a failing registration (authentication failure / unknown subscriber).

### 3.9 Other NFs present in an Open5GS deployment

| NF | Role |
|----|------|
| PCF | Policy and charging rules for sessions and access |
| NSSF | Network slice selection |
| BSF | Binding support (maps UE IP to PCF) |
| SCP | Service communication proxy (indirect routing) |

---

## 4. Interfaces N1, N2, N3, N4, N6

| Interface | Between | Protocol stack | Transport / port | Wireshark filter |
|-----------|---------|----------------|------------------|------------------|
| **N1** | UE ↔ AMF | NAS-5GS (5GMM/5GSM), tunneled inside RRC (radio) and NGAP | via N2 | `nas-5gs` |
| **N2** | gNB ↔ AMF | **NGAP** over **SCTP** | SCTP **38412** | `ngap` / `sctp` |
| **N3** | gNB ↔ UPF | **GTP-U** | UDP **2152** | `gtp` |
| **N4** | SMF ↔ UPF | **PFCP** | UDP **8805** | `pfcp` |
| **N6** | UPF ↔ Data Network | IP (IPv4/IPv6) | native IP | `ip`, `icmp`, `dns`, ... |
| SBI | NF ↔ NF (core) | HTTP/2 + JSON | TCP (SBI ports, e.g. 7777 **(default)**) | `http2.data.data \|\| http2.headers` |

The README's recommended Wireshark filter covers all of these at once:

```
http2.data.data || http2.headers || nas-5gs || gtp || ngap || sctp || pfcp
```

### 4.1 N1: UE ⇄ AMF (NAS)

Logical interface; messages physically travel in RRC (UE→gNB) and NGAP (gNB→AMF). Typical messages seen in the lab:

- Registration Request (with SUCI), Authentication Request/Response, Security Mode Command/Complete, Registration Accept/Complete
- UL/DL NAS Transport carrying **PDU Session Establishment Request/Accept**
- Deregistration

After the Security Mode Command, NAS is ciphered and integrity-protected; Wireshark may show later messages as encrypted unless NAS keys are configured.

### 4.2 N2: gNB ⇄ AMF (NGAP)

- **NG Setup Request/Response:** gNB announces PLMN, tracking area and supported slices; AMF answers with its capabilities. Appears first when the gNB container starts.
- **Initial UE Message**, **Uplink/Downlink NAS Transport:** carry NAS.
- **Initial Context Setup Request/Response:** security context and registration accept.
- **PDU Session Resource Setup Request/Response:** carry N2 SM info: UPF TEID/IP, QoS profile, and the gNB's tunnel info in the response.
- **UE Context Release**, **Paging**, handover messages.

### 4.3 N3: gNB ⇄ UPF (GTP-U)

- One tunnel per PDU session, identified by **TEID**; QFI is carried in the PDU Session Container extension header.
- **Test:** `ping` from the UE through the tunnel interface; filter `gtp` shows each ICMP packet encapsulated (outer IP gNB↔UPF, UDP 2152, GTP-U header, inner IP UE↔destination).

```
 ┌──────────┬─────────┬──────────┬────────────────────┬─────────────────┐
 │ Outer IP │ UDP 2152│  GTP-U   │ Ext. hdr (QFI)     │ Inner UE packet │
 │ gNB↔UPF  │         │ (TEID)   │                    │ (e.g. ICMP)     │
 └──────────┴─────────┴──────────┴────────────────────┴─────────────────┘
```

### 4.4 N4: SMF ⇄ UPF (PFCP)

- **PFCP Association Setup** at start-up (SMF and UPF find each other).
- **Session Establishment Request/Response** when a PDU session is created: carries PDR, FAR, QER, URR and allocates the UPF-side TEID and the UE IP.
- **Session Modification** after the gNB's tunnel endpoint is known.
- **Session Report** (e.g. downlink data notification), **Session Deletion**, **Heartbeat**.

### 4.5 N6: UPF ⇄ Data Network

- The exit towards the outside (Internet or test server). In the lab, the UPF forwards the UE's traffic through the host/Docker network with NAT.
- Seen in Wireshark as plain IP: ICMP echo, DNS, HTTP, etc., with the **UE's IP address** as source on the UPF's TUN interface and the host IP after NAT.

### 4.6 Related reference points

| Interface | Between | Purpose |
|-----------|---------|---------|
| N7 | SMF ↔ PCF | Session policy |
| N8 | AMF ↔ UDM | Subscription data, registration |
| N10 | SMF ↔ UDM | Session subscription data |
| N11 | AMF ↔ SMF | Session management relay |
| N12 | AMF ↔ AUSF | Authentication |
| N13 | AUSF ↔ UDM | Auth vectors |
| N15 | AMF ↔ PCF | Access policy |
| N22 | AMF ↔ NSSF | Slice selection |
| Nnrf | all NFs ↔ NRF | Registration, discovery |

---

## 5. End-to-end procedures as seen in the lab

### 5.1 Start-up phase (no UE yet)

1. NFs start and **register at the NRF** (SBI, HTTP/2).
2. SMF and UPF set up the **PFCP association** (N4).
3. gNB starts and performs **NG Setup** with the AMF (N2).

### 5.2 UE registration

```
 UE            gNB             AMF            AUSF           UDM/UDR
  │ RRC Setup    │               │               │               │
  │─────────────►│               │               │               │
  │ NAS Registration Request (SUCI)                              │
  │─────────────►│ NGAP Initial UE Message ──────►│               │
  │              │               │ Nausf_UEAuthentication ───────►│
  │              │               │               │ Nudm_UEAuthentication_Get
  │              │               │               │──────────────►│ (SUCI→SUPI, vector)
  │ NAS Authentication Request (RAND, AUTN)       │               │
  │◄─────────────│◄──────────────│               │               │
  │ NAS Authentication Response (RES*)            │               │
  │─────────────►│──────────────►│───────────────►│ verify, K_SEAF
  │ NAS Security Mode Command / Complete          │               │
  │◄────────────►│◄─────────────►│               │               │
  │              │               │ Nudm_UECM / SDM (registration, subscription)
  │ NGAP Initial Context Setup + NAS Registration Accept          │
  │◄─────────────│◄──────────────│               │               │
  │ Registration Complete        │               │               │
  │─────────────►│──────────────►│               │               │
```

**If registration fails**, check: IMSI/K/OPc in MongoDB vs. UE config, PLMN (MCC/MNC) in gNB/AMF/UE, slice (SST/SD) and DNN in subscription.

### 5.3 PDU session establishment

```
 UE        gNB        AMF         SMF         UPF
  │ NAS PDU Session Establishment Request (in UL NAS Transport)
  │──────►│─────────►│ Nsmf_PDUSession_CreateSMContext (N11)
  │       │          │────────────►│ UPF selection (NRF)
  │       │          │             │ PFCP Session Establishment (N4)
  │       │          │             │───────────►│ (UE IP, UPF TEID)
  │       │          │◄────────────│◄───────────│
  │       │ NGAP PDU Session Resource Setup Request (N2 SM info + NAS Accept)
  │       │◄─────────│
  │ RRC Reconfiguration + PDU Session Establishment Accept (UE IP)
  │◄──────│
  │       │ NGAP PDU Session Resource Setup Response (gNB TEID)
  │       │─────────►│ UpdateSMContext ──►│ PFCP Session Modification
  │◄══════ GTP-U (N3) ═════► UPF ◄═════ IP (N6) ═════► Data Network
```

### 5.4 Quick verification checklist

| Step | What to check | Where |
|------|---------------|-------|
| 1 | Containers running | `docker ps` |
| 2 | gNB ↔ AMF connected | Wireshark `ngap` → NG Setup Response |
| 3 | UE registered | `nas-5gs` → Registration Accept |
| 4 | PDU session up | `pfcp` Session Establishment; `ngap` PDU Session Resource Setup |
| 5 | Data flows | UE `ping` → Wireshark `gtp` |

---

## 6. Identifiers and values used in the lab

From the template README (subscriber provisioning example):

| Item | Example value | Meaning |
|------|---------------|---------|
| IMSI / SUPI | `001011234567891` | MCC `001`, MNC `01`, MSIN `1234567891` (test PLMN) |
| K, OPc | `000…0` (32 hex zeros) | Example credentials for the test subscriber |
| DNN / APN | `internet` | Data network name |
| Slice | SST `01`, SD `1` (arguments of `add_ue_with_slice`) | S-NSSAI of the subscription |
| WebUI | `http://localhost:9999`, user `admin` | Subscriber management (change the default password) |
| Docker bridge | `"bip": "172.20.0.1/24"` in `/etc/docker/daemon.json` | docker0 subnet |
| Host IP | `HOST_IP_ADDRESS` in `build-files/open5gs.env` | Must be set to the VM's IP |

General 5G identifiers: **SUPI** (permanent), **SUCI** (concealed, sent over the air), **5G-GUTI** (temporary), **GUAMI** (AMF identity), **S-NSSAI** (slice), **DNN**, **PDU Session ID**, **QFI**, **TEID** (GTP-U), **SEID** (PFCP).

---

## 7. Security in brief

- **Mutual authentication** with 5G-AKA (AMF/SEAF → AUSF → UDM/ARPF).
- **Privacy:** SUPI is never sent in clear; the UE sends the SUCI (ECIES-encrypted with the home network public key). Note that a lab may run with the "null scheme", in which case the SUCI contains the plain IMSI, which is convenient for analysis.
- **Key hierarchy:** K → CK/IK → K_AUSF → K_SEAF → K_AMF → NAS keys, K_gNB → RRC/UP keys.
- **NAS** ciphering/integrity between UE and AMF; **RRC/UP** security between UE and gNB.
- **SBI** uses HTTP/2; TLS and OAuth2 are optional in a lab (traffic is readable in Wireshark; in production it would be protected).

---

## 8. Relevance for the AI Network Monitoring project

The testbed generates realistic 5G traffic at several observation points. Candidate **data sources** for monitoring and analysis (to be aligned with the sprint plan and your module):

| Observation point | Data | Possible features / use |
|-------------------|------|-------------------------|
| N1 / N2 | NAS and NGAP message types, timing, failure causes | Registration rate, authentication failures, signaling storms, abnormal procedures |
| SBI | HTTP/2 requests/responses between NFs | NF registration events, error codes, latency per service |
| N4 | PFCP session setup/modify/delete | Session churn, session count per UPF |
| N3 | GTP-U flows (TEID, size, rate) | Throughput per UE/session, anomaly detection on user traffic |
| N6 | IP flows | Traffic classification, volume, destinations |

**PacketRusher** can produce many UEs/sessions, which is useful for creating load and abnormal-behaviour scenarios, while **UERANSIM** is better for single-UE functional tests and protocol analysis.

---

## 9. Setup summary (from the template README)

1. Ubuntu 26.04 VM (recommended: 4 cores, 8 GB RAM, 50 GB disk; not WSL because of SCTP).
2. Install: `git`, `dkms`, MongoDB shell, Wireshark, Docker + Compose, `gtp5g` kernel module, VS Code.
3. Set `bip` in `/etc/docker/daemon.json`, reboot.
4. Set `HOST_IP_ADDRESS` in `build-files/open5gs.env`.
5. Start the core + PacketRusher scenario:
   ```bash
   docker compose -f compose-files/basic/packetrusher/docker-compose.yaml --env-file=build-files/open5gs.env up -d
   ```
6. Add the subscriber via WebUI (`localhost:9999`) or `open5gs-dbctl add_ue_with_slice ...`.
7. Capture with Wireshark on `any` using the filter in section 4.
8. Start the UERANSIM scenario and test with `ping`; stop with `docker compose ... down`.

Subscriber data persists in the database across container restarts.

---

## 10. Glossary

| Term | Meaning |
|------|---------|
| 5GC / 5GS | 5G Core / 5G System |
| AKA | Authentication and Key Agreement |
| DNN | Data Network Name |
| GTP-U | GPRS Tunnelling Protocol, user plane |
| NAS | Non-Access Stratum |
| NGAP | NG Application Protocol |
| PFCP | Packet Forwarding Control Protocol |
| SBA / SBI | Service-Based Architecture / Interface |
| SCP | Service Communication Proxy |
| SCTP | Stream Control Transmission Protocol |
| S-NSSAI | Single Network Slice Selection Assistance Information |
| SUCI / SUPI | Concealed / permanent subscriber identifier |
| TEID | Tunnel Endpoint Identifier |

---

## 11. References

- Open5GS documentation: https://open5gs.org/open5gs/docs/
- UERANSIM wiki: https://github.com/aligungr/UERANSIM/wiki
- PacketRusher wiki: https://github.com/HewlettPackard/PacketRusher/wiki
- 3GPP TS 23.501 (architecture), TS 23.502 (procedures), TS 33.501 (security), TS 38.413 (NGAP), TS 29.244 (PFCP)
- Project documents in the repo: `Handbook.md`, `docs/ueransim.md`, `docs/deployments.md`, `docs/compose.md`
