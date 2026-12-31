# Dashboard review with simulated data (Tamim)

Date: 31.12.2026. The dashboard prototype was started with `SIMULATE=1` in the Ubuntu VM. No real 5G data is used in this test. The code itself follows in a later sprint.

## Pages

| Page | Result |
|---|---|
| Network map | Works. All network functions, both UEs and the interfaces are visible |
| Live metrics | Works. Six charts, updated every 5 seconds |
| Alerts & root cause | Works. Shows cause, evidence and a proposed fix |
| AI assistant | Works. Answers the prepared question about UE2 correctly |
| Fault lab | Works. The PDU-session fault was injected from here |
| Experiments | Not tested yet, no experiment data available |

## Test: simulated PDU-session failure of UE2

- The map marks UE2 red and SMF orange.
- The number of PDU sessions drops from 2 to 1.
- The rule-based check and the AI anomaly detection both report the problem.
- The root cause names the missing DNN `internet` in the subscriber profile.

Screenshots: `docs/images/sprint2/dashboard-1` to `dashboard-5`. Final screenshots with real 5G data will be stored in `results/screenshots/`.

## Points to improve

1. The same alert is repeated every 5 seconds. Repeated alerts should be grouped.
2. Long messages in the alert table are cut off.
3. The packet loss chart shows an unclear axis (`0.000000`) when there is no loss.
4. The label "N4 / PFCP" on the map overlaps the border of the control plane box.
5. At 100 % browser zoom the map does not fit on one screen.
6. The AI needs about 3 minutes of normal data before it can detect anomalies. This should be explained on the page.
