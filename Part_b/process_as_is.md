# Flowchart
```mermaid
flowchart LR
 subgraph DRV["Driver"]
  D1["Fill defect slip (M)"]
  D2["Call depot or send WhatsApp photos (M)"]
 end
 subgraph SUP["Workshop supervisor"]
  S1["Open job card in register (M)"]
  S2["Decide own mechanic or partner garage"]
  S3["Write expected out date on whiteboard (M)"]
  S4["Check truck and release"]
  S5["Call garage about mismatch (M)"]
 end
 subgraph MEC["Mechanic"]
  M1["Write parts chit and walk to store (M)"]
  M2["Fix small job"]
 end
 subgraph GAR["Partner garage"]
  G1["Send estimate"]
  G2["Do repair"]
  G3["Send invoice"]
  G4["Send revised invoice"]
 end
 subgraph DM["Depot manager"]
  DM1["Approve estimate 25,000 to 1.5 lakh on WhatsApp (M)"]
 end
 subgraph FAR["Farah"]
  F1["Approve estimate above 1.5 lakh from photo of quote (M)"]
 end
 subgraph ACC["Accounts"]
  A1["Match invoice to approved estimate (M)"]
  A2["Put invoice on hold"]
  A3["Pay garage in Tally"]
 end

 D1 -- "⏱ up to 25 min (shadowing)" --> S1
 D2 --> S1
 S1 --> S2
 S2 -- "small job" --> M1 --> M2 --> S4
 S2 -- "big job" --> G1
 G1 -- "⏱ 1-2 days with depot manager (Farah)" --> DM1
 DM1 -- "above 1.5 lakh" --> F1
 DM1 --> G2
 F1 --> G2
 G2 --> S3 --> S4
 S4 -- "⏱ truck off road 4.5 days average (Farah)" --> G3
 G3 --> A1
 A1 -- "matches" --> A3
 A1 -- "does not match (about 30%, Farah)" --> A2
 A2 --> S5 --> G4
 G4 -- "⏱ about 9 days to clear (Neha)" --> A1
```
Three worst delays
(1) Truck off road, 4.5 days on average (Farah). Pain point -> VOR and ₹18,000 lost per truck per day.

(2) Held invoice, about 9 days (Neha). Pain point -> late-paid garages, and two Nagpur garages have stopped taking KFL trucks.

(3) Estimate waiting for approval, 1 or 2 days (Farah). Pain point -> slow approvals, which add to VOR.
