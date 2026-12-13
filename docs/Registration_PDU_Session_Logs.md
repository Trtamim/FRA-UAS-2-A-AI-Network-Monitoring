# Registration and PDU-Session Procedures: How Success and Failure Look in the Logs

**Project:** FRA-UAS 2-A AI Network Monitoring (Mobile Computing, WS 2026/27)
**Issue:** "Registration and PDU-session procedures and how success/failure looks in the logs"
**Testbed:** Open5GS 5GC + UERANSIM / PacketRusher, started with Docker Compose, observed with Wireshark

> **Please read first.**
> - The procedures follow 3GPP TS 23.502 (5.2, 4.2.2, 4.3.2), TS 24.501 (NAS, cause codes), TS 38.413 (NGAP) and TS 29.244 (PFCP).
> - The **log excerpts are illustrative**. Exact wording, file/line references, timestamps and IDs differ between Open5GS / UERANSIM versions and your configuration. Use them as patterns to search for, and replace them with real excerpts from your own runs (a "capture your own evidence" checklist is in section 9).
> - Container/service names below (`amf`, `smf`, ...) are placeholders. Check `docker compose ps` for the real ones.

---

## 1. Overview

Two procedures must succeed before a UE can send user data:

| Step | Procedure | Result | Main NFs |
|------|-----------|--------|----------|
| 0 | gNB start-up: **NG Setup** | gNB known to AMF (N2 up) | gNB, AMF |
| 1 | **Registration** (incl. authentication and security mode) | UE is `5GMM-REGISTERED`, has a 5G-GUTI | UE, gNB, AMF, AUSF, UDM/UDR |
| 2 | **PDU Session Establishment** | UE has an IP address and a GTP-U tunnel | UE, gNB, AMF, SMF, UPF (PCF, UDM) |
| 3 | **Data transfer** | Traffic flows over N3 and N6 | gNB, UPF |

Each step can be verified in **three places**: the container logs of each NF, the UE/gNB logs, and the Wireshark capture.

```
 NG Setup ─► Registration ─► PDU Session Establishment ─► Data (ping)
   (N2)      (N1/N2/SBI)        (N1/N2/N11/N4/N3)           (N3/N6)
```

---

## 2. Where to look

| Source | Command / tool | Shows |
|--------|----------------|-------|
| NF logs (Open5GS) | `docker compose -f <compose-file> --env-file=build-files/open5gs.env logs -f amf smf upf` | NF-side view of each procedure |
| One NF, recent lines | `docker compose ... logs --tail 200 amf` | Last events |
| Filtered | `docker compose ... logs amf \| grep -iE "warn\|error"` | Problems only |
| UE / gNB logs (UERANSIM) | `docker compose -f compose-files/basic/ueransim/docker-compose.yaml ... logs -f` | RAN-side view |
| Interactive UE state | `nr-cli` inside the UERANSIM container (`nr-cli --dump`, then `nr-cli <node> --exec "ps-list"`) | UE registration / PDU session state |
| Packet capture | Wireshark, interface `any`, filter from README: `http2.data.data \|\| http2.headers \|\| nas-5gs \|\| gtp \|\| ngap \|\| sctp \|\| pfcp` | Exact messages and cause codes |
| Subscriber data | WebUI `http://localhost:9999` | Whether the IMSI/slice/DNN exist |

Open5GS log line structure (typical):

```
MM/DD HH:MM:SS.mmm: [<nf>] <LEVEL>: <message> (../src/<nf>/<file>.c:<line>)
```

- `<nf>`: component such as `amf`, `gmm` (5GMM state machine), `smf`, `gsm` (5GSM), `upf`, `pfcp`, `sbi`, `ngap`.
- `<LEVEL>`: `INFO`, `WARNING`, `ERROR`, `FATAL` (and `DEBUG`/`TRACE` if enabled).
- UE tags such as `[suci-0-001-01-...]` or `[imsi-001011234567891]` identify the subscriber.

---

## 3. Procedure 0: NG Setup (gNB ↔ AMF, N2)

### 3.1 Flow

```
 gNB                                   AMF
  │── SCTP INIT (port 38412) ─────────►│
  │◄─ SCTP INIT-ACK / established ─────│
  │── NGAP NG Setup Request ──────────►│  (PLMN, TAC, slices, gNB name)
  │◄─ NGAP NG Setup Response ──────────│  (AMF name, GUAMI, relative capacity)
```

### 3.2 Success

**gNB (UERANSIM), illustrative:**
```
[sctp] [info] Trying to establish SCTP connection... (<amf-ip>:38412)
[sctp] [info] SCTP connection established (<amf-ip>:38412)
[ngap] [debug] Sending NG Setup Request
[ngap] [debug] NG Setup Response received
[ngap] [info] NG Setup procedure is successful
```

**AMF (Open5GS), illustrative:**
```
[amf] INFO: gNB-N2 accepted[<gnb-ip>]:<port> in ng-path module
[amf] INFO: gNB-N2 accepted[<gnb-ip>] in master_sm module
[amf] INFO: [Added] Number of gNBs is now 1
```

**Wireshark:** `sctp` INIT/INIT-ACK/COOKIE-ECHO, then `ngap` *NGSetupRequest* → *NGSetupResponse*.

### 3.3 Failure patterns

| Symptom | Log pattern (gNB) | Log pattern (AMF) | Typical cause | Fix |
|---------|-------------------|-------------------|---------------|-----|
| SCTP never connects | `SCTP connection failed` / repeated "Trying to establish SCTP connection" | nothing | Wrong AMF IP/port in gNB config, AMF not running, wrong Docker network, **WSL** (SCTP issues) | Check IPs/`HOST_IP_ADDRESS`, `docker compose ps`, run on a real Ubuntu VM |
| NG Setup rejected | `NG Setup Failure received` (with cause, e.g. unknown PLMN / TAC) | `WARNING` about PLMN / TAC not served | MCC/MNC or TAC mismatch between gNB and AMF config | Align PLMN/TAC in gNB and AMF configs |
| gNB drops later | SCTP shutdown / association lost | gNB removed ("Number of gNBs is now 0") | AMF restart, network issue | Restart gNB after AMF is ready |

---

## 4. Procedure 1: Registration

### 4.1 Flow (summary)

```
 UE         gNB          AMF          AUSF         UDM/UDR
  │ RRC Setup (RRC-CONNECTED)
  │ Registration Request (SUCI, 5GMM cap, requested NSSAI)
  │──────────►│ Initial UE Message ►│
  │           │             │ Nausf_UEAuthentication_Authenticate ►│
  │           │             │             │ Nudm_UEAuthentication_Get ►│  SUCI→SUPI, AV
  │ Authentication Request (RAND, AUTN)  ◄│
  │ Authentication Response (RES*) ─────►│  verify (HXRES*/RES*)
  │ Security Mode Command / Complete ◄──►│  NAS security activated
  │           │             │ Nudm_UECM_Registration, Nudm_SDM_Get (subscription), PCF
  │           │◄ Initial Context Setup Request (Registration Accept)
  │ Registration Accept ◄───│
  │ Registration Complete ─►│
  │ → state: 5GMM-REGISTERED, CM-CONNECTED, 5G-GUTI assigned
```

### 4.2 Success: what you should see

**Wireshark (`nas-5gs` / `ngap`), in order:**
1. `InitialUEMessage` with NAS **Registration request** (SUCI visible; with null scheme it contains the plain IMSI).
2. HTTP/2 `POST /nausf-auth/v1/ue-authentications` and `POST /nudm-ueau/v1/.../security-information/generate-auth-data` (SBI).
3. NAS **Authentication request** (DL) → **Authentication response** (UL).
4. NAS **Security mode command** → **Security mode complete**.
5. HTTP/2 to UDM/UDR for registration and subscription data (`nudm-uecm`, `nudm-sdm`).
6. NGAP **InitialContextSetupRequest** containing NAS **Registration accept** (5G-GUTI, allowed NSSAI).
7. NGAP **InitialContextSetupResponse**, then NAS **Registration complete**.

**AMF log, illustrative:**
```
[amf] INFO: InitialUEMessage
[amf] INFO: RAN_UE_NGAP_ID[1] AMF_UE_NGAP_ID[1] TAC[1] CellID[0x...]
[gmm] INFO: Registration request
[gmm] INFO: [suci-0-001-01-0000-0-0-1234567891] SUCI
...
[gmm] INFO: [imsi-001011234567891] Registration complete
```

**UE log (UERANSIM), illustrative:**
```
[rrc] [debug] UE switches to state [RRC-CONNECTED]
[nas] [debug] Initial registration is triggered
[nas] [debug] Authentication Request received
[nas] [debug] Security Mode Command received
[nas] [info]  Initial Registration is successful
```

**State check:** `nr-cli <ue> --exec "status"` should report `RM-REGISTERED` / `MM-REGISTERED` (exact wording depends on UERANSIM version).

### 4.3 Failure patterns

Each row lists *where* the failure appears. For NAS rejects, the 5GMM **cause value** is in the *Registration reject* message (TS 24.501 §9.11.3.2).

| # | Symptom | Where it shows | Typical cause | Fix |
|---|---------|----------------|---------------|-----|
| R1 | **Unknown subscriber** | UDM/UDR/AMF `WARNING`/`ERROR` like "Cannot find SUPI/IMSI in DB"; UE gets Registration reject (e.g. cause #3 *Illegal UE* or #7 *5GS services not allowed*) | IMSI not in MongoDB, or typo/wrong PLMN digits | Add subscriber (WebUI or `open5gs-dbctl add_ue_with_slice ...`) with the **exact** IMSI from the UE config |
| R2 | **MAC failure** | AMF/AUSF: `Authentication failure (MAC failure)`; Wireshark: NAS *Authentication failure*, 5GMM cause **#20 MAC failure** | Wrong **K or OPc** (UE config vs DB) | Make K/OPc identical in UE config and database |
| R3 | **Sync failure** | `Authentication failure (Synch failure)`, cause **#21** + AUTS | SQN mismatch (DB sequence number vs. UE) | Usually self-healing via resync; if repeated, re-add subscriber / reset SQN |
| R4 | **PLMN not allowed** | Registration reject cause **#11 PLMN not allowed** | MCC/MNC in UE ≠ network PLMN | Align UE `mcc/mnc` with AMF/gNB config |
| R5 | **Tracking area not allowed / no suitable cells** | Reject cause **#12 / #15** | TAC mismatch | Align TAC in UE/gNB/AMF |
| R6 | **No network slice available** | Reject cause **#62 No network slices available**; AMF/NSSF warning about S-NSSAI | Requested S-NSSAI (SST/SD) not in the subscription or not supported by AMF | Add slice to subscriber; align SST/SD in UE, gNB and AMF configs |
| R7 | **Security capability mismatch** | Cause **#23 UE security capabilities mismatch** or *Security mode reject* (#24) | Algorithm lists in UE vs. AMF `security` config (integrity/ciphering order) | Make at least one common NIA/NEA algorithm available |
| R8 | **Congestion / overload** | Cause **#22 Congestion**; high load in logs | Too many UEs (PacketRusher), AMF overloaded | Reduce rate, scale or tune config |
| R9 | **NF not found / SBI error** | AMF logs `ERROR` about failing to discover/connect AUSF/UDM/NRF; HTTP/2 status **404/500/503** in Wireshark | NF not registered with NRF, container crashed, wrong SBI address | `docker compose ps`; check NRF registrations (`PUT /nnrf-nfm/v1/nf-instances/...`); restart NF |
| R10 | **No response at all** | UE: repeated retransmissions / timer expiry (T3510); AMF shows no `InitialUEMessage` | N2 not up (see NG Setup), wrong gNB/AMF address | Fix NG Setup first |
| R11 | **Registration works only the first time** | Later attempts show "Known UE" mismatches, 5G-GUTI errors | Stale UE context after restart of only one side | Restart UE + gNB + AMF together; clear state |

**Reading a reject in Wireshark:** select the NAS message → `5GS Mobility Management Message Type: Registration reject` → field **5GMM cause**.

---

## 5. Procedure 2: PDU Session Establishment

### 5.1 Flow (summary)

```
 UE        gNB        AMF         SMF          UPF         UDM/PCF
  │ UL NAS Transport: PDU Session Establishment Request (PSI, DNN, S-NSSAI, type)
  │──────►│─────────►│ Nsmf_PDUSession_CreateSMContext ►│
  │       │          │             │ Nudm_SDM_Get (SM subscription), Npcf_SMPolicyControl_Create
  │       │          │             │ UPF selection; PFCP Session Establishment Request ►│
  │       │          │             │◄ PFCP Session Establishment Response (UE IP, UPF TEID)
  │       │          │◄ N1N2MessageTransfer (NAS Accept + N2 SM info)
  │       │◄ NGAP PDU Session Resource Setup Request
  │◄ RRC Reconfiguration + NAS PDU Session Establishment Accept (UE IP)
  │       │─ NGAP PDU Session Resource Setup Response (gNB TEID) ►│
  │       │          │ UpdateSMContext ►│ PFCP Session Modification ►│  (adds gNB TEID)
  │ ◄════════ GTP-U (N3) ═══════► UPF ◄══════ IP (N6) ══════►
```

### 5.2 Success: what you should see

**Wireshark, in order:**
1. NAS *UL NAS transport* containing **PDU session establishment request**.
2. HTTP/2 `POST /nsmf-pdusession/v1/sm-contexts` (AMF → SMF).
3. HTTP/2 calls from SMF to UDM (`nudm-sdm`) and PCF (`npcf-smpolicycontrol`).
4. **PFCP Session Establishment Request/Response** (SMF ↔ UPF) with PDR/FAR/QER and UE IP.
5. NGAP **PDUSessionResourceSetupRequest** with NAS **PDU session establishment accept** (UE IP, QoS rules, DNN).
6. NGAP **PDUSessionResourceSetupResponse** (gNB tunnel info).
7. **PFCP Session Modification Request/Response**.
8. `gtp` packets after the first user data (e.g. ICMP).

**SMF / UPF log, illustrative:**
```
[amf] INFO: [imsi-001011234567891:1:11][0:0:NULL] /nsmf-pdusession/v1/sm-contexts
[smf] INFO: [Added] Number of SMF-UEs is now 1
[smf] INFO: [Added] Number of SMF-Sessions is now 1
[upf] INFO: [Added] Number of UPF-Sessions is now 1
[upf] INFO: UE F-SEID[CP:... UP:...] APN[internet] PDN-Type[1] IPv4[10.45.0.2] IPv6[]
```
Look for: **the IP address assigned to the UE**, **the DNN (`internet`)** and **"Number of ...-Sessions is now N"**.

**UE log (UERANSIM), illustrative:**
```
[nas] [debug] Sending PDU Session Establishment Request
[nas] [info]  PDU Session establishment is successful PSI[1]
[app] [info]  Connection setup for PDU session[1] is successful,
              TUN interface[uesimtun0, 10.45.0.2] is up.
```

**Data-plane proof:**
```bash
ping -I uesimtun0 8.8.8.8      # run in the UE container/namespace
```
Wireshark `gtp` shows each ICMP echo encapsulated between gNB and UPF (UDP 2152); the reply returns the same way.

### 5.3 Failure patterns

The 5GSM **cause value** is inside the NAS *PDU session establishment reject* (TS 24.501 §9.11.4.2).

| # | Symptom | Where it shows | Typical cause | Fix |
|---|---------|----------------|---------------|-----|
| P1 | **Missing/unknown DNN** | Reject 5GSM cause **#27 Missing or unknown DNN**; SMF `WARNING` | DNN requested by UE (e.g. `internet`) not in subscription or SMF/UPF config | Align DNN in UE config, subscriber (APN field), SMF and UPF configs |
| P2 | **Not subscribed** | Cause **#33 Requested service option not subscribed** | Subscriber has no session/slice data for this DNN + S-NSSAI | Re-add subscriber with correct slice and DNN |
| P3 | **Slice mismatch** | Cause **#69 / #67 insufficient resources for slice (and DNN)** or no SMF found for S-NSSAI | S-NSSAI in request not served by any SMF/UPF | Align SST/SD in UE, subscription, SMF and UPF |
| P4 | **UPF unreachable (PFCP)** | SMF `ERROR`/`WARNING`: PFCP association not established / request timeout / "no UPF"; Wireshark: *PFCP Session Establishment Request* without response; cause **#38 Network failure** or **#26 Insufficient resources** towards UE | UPF container not running, wrong PFCP address (UDP 8805), UPF not associated | Check UPF container/logs, PFCP IPs in SMF/UPF configs, `pfcp` heartbeat |
| P5 | **PFCP rejected** | PFCP response with cause not "Request accepted" (e.g. rule creation failure) | Invalid rule, UPF TUN/interface problem | Read PFCP Cause IE; check UPF logs for TUN/`ogstun` errors |
| P6 | **No IP address / pool exhausted** | SMF: IP allocation failure; cause #26 | UE subnet pool too small or misconfigured | Check `subnet` / `session` pool in SMF/UPF config |
| P7 | **PDU session type not supported** | Cause **#28 Unknown PDU session type** / **#50-#51 only IPv4/IPv6 allowed** | UE requests IPv4v6 / unsupported type | Request supported type |
| P8 | **SBI failure SMF↔UDM/PCF** | HTTP/2 4xx/5xx in Wireshark; SMF `ERROR` | NF down or not discoverable via NRF | Check NRF registration, container health |
| P9 | **Session set up but no data** | Session logs look fine, `ping` gets no reply; `gtp` shows only uplink packets or none | Missing IP forwarding/NAT on host, wrong N3 address (gNB/UPF), firewall, `gtp5g` module missing (PacketRusher) | `sysctl net.ipv4.ip_forward`, NAT rules, `modinfo gtp5g`, check GTP-U IPs and TEIDs |
| P10 | **Session lost after idle** | UPF Session Report, AMF paging, later release | UE went CM-IDLE; or gNB released context | Check Service Request after paging; see section 6 |
| P11 | **Request ignored** | No SMF log at all after NAS request | UE not registered, or AMF could not select an SMF (NRF discovery failure) | Verify registration first; check AMF `nsmf` discovery messages |

**Reading a reject in Wireshark:** NAS message *PDU session establishment reject* → field **5GSM cause**.

---

## 6. Other procedures worth recognizing in the logs

| Procedure | Trigger | Key log/capture markers |
|-----------|---------|-------------------------|
| **Deregistration** | UE switches off / `nr-cli ... deregister` | NAS *Deregistration request/accept*; AMF removes UE ("Number of AMF-UEs is now 0"); SMF/UPF sessions removed |
| **PDU session release** | UE/network releases session | NAS *PDU session release command/complete*; PFCP **Session Deletion**; "Number of UPF-Sessions" decreases |
| **UE context release (to idle)** | Inactivity | NGAP *UEContextReleaseRequest/Command/Complete*; PFCP modification (buffering) |
| **Service Request** | UE or downlink data wakes idle UE | NAS *Service request*; NGAP *InitialContextSetup*; PFCP modification |
| **Paging** | Downlink data for idle UE | PFCP *Session Report* (DL data) → AMF → NGAP *Paging* |

---

## 7. Troubleshooting decision tree

```
UE does not get a data connection
│
├─ Is the gNB connected?  (AMF log: "Number of gNBs is now 1"; Wireshark: NGSetupResponse)
│     NO → fix SCTP/IP/PLMN/TAC (section 3.3)
│
├─ Does the UE register?  (UE log: "Initial Registration is successful"; NAS Registration accept)
│     NO → read the 5GMM cause in Registration reject / authentication failure
│          #20 → K/OPc   #21 → SQN   #11 → PLMN   #12/#15 → TAC   #62 → slice   #3/#7 → subscriber
│
├─ Does the PDU session establish?  (UE log: "PDU Session establishment is successful"; NAS Accept)
│     NO → read the 5GSM cause in PDU session establishment reject
│          #27 → DNN   #33 → subscription   #69/#67 → slice   #26/#38 → UPF/PFCP/resources
│
└─ Does data flow?  (ping on uesimtun0; Wireshark `gtp`)
      NO → IP forwarding/NAT, N3 IP/TEID, UPF TUN interface, gtp5g module
```

Quick commands:

```bash
docker compose -f <compose-file> --env-file=build-files/open5gs.env ps
docker compose -f <compose-file> --env-file=build-files/open5gs.env logs --tail 100 amf smf upf
modinfo gtp5g                          # kernel module present (PacketRusher)
sysctl net.ipv4.ip_forward             # should be 1 on the Docker host
```

---

## 8. Using the logs for AI-based monitoring

The log lines and protocol messages above are natural **event types** for a monitoring pipeline.

### 8.1 Candidate event extraction

| Event | Source | Pattern (example, adapt to your logs) | Meaning |
|-------|--------|----------------------------------------|---------|
| `gnb_connected` | AMF log | `gNB-N2 accepted` / `Number of gNBs is now` | N2 up |
| `reg_request` | AMF log / `nas-5gs` | `Registration request` | Registration started |
| `auth_failure` | AMF/AUSF log / NAS cause 20,21 | `Authentication failure` | Credential or SQN problem |
| `reg_success` | AMF log | `Registration complete` | UE registered |
| `reg_reject` | NAS | Registration reject + 5GMM cause | Failure with reason |
| `pdu_request` | AMF log | `/nsmf-pdusession/v1/sm-contexts` | Session requested |
| `pfcp_est` | SMF/UPF log, `pfcp` | `Session Establishment` | Session on UPF |
| `pdu_success` | UE log / NAS Accept | `PDU Session establishment is successful` | Session ready |
| `pdu_reject` | NAS | PDU session reject + 5GSM cause | Failure with reason |
| `sessions_count` | SMF/UPF log | `Number of ...-Sessions is now N` | Load indicator |
| `sbi_error` | Wireshark `http2` | status ≥ 400 | NF problem |

### 8.2 Derived metrics / features (ideas)

- Registration **success rate** and **failure rate per cause**, per time window.
- **Procedure latency:** time from *Registration request* to *Registration complete*; from *PDU session request* to *Accept*.
- Number of **active sessions** (from "Number of ...-Sessions" counters) and session setup rate.
- **Signaling intensity** per UE or per gNB (messages/second), useful to detect signaling storms (e.g. generated with PacketRusher).
- **Error burst detection:** many identical failures in a short time (e.g. repeated MAC failures could indicate a misconfigured or malicious UE).
- N3 **throughput / packet-size profiles** per TEID for anomaly detection on user traffic.

### 8.3 Simple parsing approach

1. Collect logs with `docker compose logs --no-color -t` (adds timestamps) or capture to file.
2. Parse with a regex per event type; normalise to JSON lines: `{ts, nf, level, event, ue_id, cause, details}`.
3. Correlate by UE identifier (`imsi-...` / `suci-...`, `RAN_UE_NGAP_ID`, `AMF_UE_NGAP_ID`) and by PDU session ID.
4. Complement with `tshark` extraction of NAS/NGAP/PFCP cause fields for exact reject causes (cause codes are often **not** printed in NF logs but are always in the capture).

Example (illustrative) `tshark` call for NAS 5GMM cause values:
```bash
tshark -r capture.pcapng -Y "nas-5gs" -T fields -e frame.time -e nas-5gs.mm.message_type -e nas-5gs.mm.5gmm_cause
```
(Field names may differ by Wireshark version: verify with `tshark -G fields | grep nas-5gs`.)

---

## 9. Evidence checklist for the report

For each scenario, store: the exact **command**, the **compose file** used, the **relevant log excerpt** (copy from your run), and a **Wireshark screenshot** or exported packet list.

| Scenario | How to produce it | Evidence to capture |
|----------|-------------------|---------------------|
| S1 gNB connects (success) | Start core, then UERANSIM gNB | gNB + AMF log lines, NGSetup in Wireshark |
| S2 Registration success | Subscriber in DB, matching UE config | AMF `Registration complete`, UE success line, NAS sequence |
| S3 Unknown subscriber | Use an IMSI that is not in the DB | UDM/UDR/AMF warning, Registration reject cause |
| S4 MAC failure | Change K or OPc in the UE config only | Authentication failure (cause 20) |
| S5 Slice not allowed | Request an SST/SD missing in the subscription | Reject cause #62 (registration) or #33/#69 (session) |
| S6 PDU session success | Registered UE with correct DNN | SMF/UPF logs, PFCP, UE IP, `ping` + `gtp` |
| S7 Wrong DNN | Change the DNN in the UE config | PDU session reject cause #27 |
| S8 UPF down | Stop the UPF container, then request a session | PFCP timeout in SMF, reject cause (#38 / #26) |
| S9 No data despite session | Disable IP forwarding / NAT on host | Session logs OK, `gtp` uplink only, no reply |

After each negative test: **restore the original configuration and restart all components**, so later tests are not affected by stale state.

---

## 10. Reference: cause codes used above

**5GMM causes (Registration / Service / Authentication), TS 24.501 §9.11.3.2**

| # | Name |
|---|------|
| 3 | Illegal UE |
| 5 | PEI not accepted |
| 6 | Illegal ME |
| 7 | 5GS services not allowed |
| 9 | UE identity cannot be derived by the network |
| 10 | Implicitly deregistered |
| 11 | PLMN not allowed |
| 12 | Tracking area not allowed |
| 15 | No suitable cells in tracking area |
| 20 | MAC failure |
| 21 | Synch failure |
| 22 | Congestion |
| 23 | UE security capabilities mismatch |
| 24 | Security mode rejected, unspecified |
| 62 | No network slices available |

**5GSM causes (PDU session), TS 24.501 §9.11.4.2**

| # | Name |
|---|------|
| 26 | Insufficient resources |
| 27 | Missing or unknown DNN |
| 28 | Unknown PDU session type |
| 29 | User authentication or authorization failed |
| 31 | Request rejected, unspecified |
| 33 | Requested service option not subscribed |
| 36 | Regular deactivation |
| 38 | Network failure |
| 43 | Invalid PDU session identity |
| 50 | PDU session type IPv4 only allowed |
| 51 | PDU session type IPv6 only allowed |
| 54 | PDU session does not exist |
| 67 | Insufficient resources for specific slice and DNN |
| 69 | Insufficient resources for specific slice |

**Key ports:** NGAP SCTP 38412 · GTP-U UDP 2152 · PFCP UDP 8805 · Open5GS WebUI TCP 9999.

---

## 11. References

- 3GPP TS 23.502 (procedures), TS 24.501 (NAS and cause codes), TS 38.413 (NGAP), TS 29.244 (PFCP), TS 33.501 (security)
- Open5GS docs: https://open5gs.org/open5gs/docs/
- UERANSIM wiki: https://github.com/aligungr/UERANSIM/wiki
- PacketRusher wiki: https://github.com/HewlettPackard/PacketRusher/wiki
- Project files: `README.md`, `Handbook.md`, `docs/ueransim.md`, `docs/deployments.md`, `docs/compose.md`
