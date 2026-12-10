# Cross-Company Shipping – Module Consultant Guide

**Scope:** Shipment orders between different production plants (sending plant → receiving plant) · **Source system:** `UED` · **Version:** 10.12.2026, final

> This guide is for SAP SD / MM module consultants. It describes the end-to-end process, the program and transaction behind each step, the maintenance tables, rollout to a new location and troubleshooting. For code-level detail see the technical documents in the repository (`docs/objeler/`, in Turkish).

## 1. Scope

Labelled stock is scanned with the PDA into a **shipment order** (BİM No) at the sending plant. The system creates the delivery against the sending → receiving plant scheduling agreement, records plate / driver, picks the labels and posts goods issue. If the delivery contains packaging material, the packaging is sent through a separate chain. At the receiving plant, goods receipt is posted after the invoice, import invoice, customs and inbound delivery.

- The solution is **plant-parameterised**: maintenance tables are keyed by sending / receiving plant and storage location. Location-dependent constants are listed in [section 8](#8-rollout-to-a-new-location).
- There are no periodic jobs; every step is driven by a user action.
- The same programs also handle storage location → storage location transfers within the same plant (`ZD06` order). This branch is outside the scope of this guide.

## 2. Key concepts

| Concept | Description |
|---------|-------------|
| BİM No / Ref. No | Shipment order number (`KYTNO`, `ZUBSD_T294`). Carries one sending plant + storage location and one receiving plant + storage location. Drawn on the PDA with *Yeni* (New) from number range `ZUBMM001` / `01`. |
| BİM label | Each box or pallet label scanned into a BİM (`ZUBSD_T293`). |
| Label block | `ZUBMM_T001-BLKAJ`. Set on scanning, removed at goods issue. A blocked label cannot be scanned into another BİM. |
| Virtual storage location | `ZUBSD_T315-DIGITAL_STLOC`. Scanned stock is moved here with 311 and waits until goods issue. |
| Open BİM | BİM without a delivery, or whose delivery has not completed goods issue (`WBSTK ≠ C`). |
| Scheduling agreement | Sending → receiving plant scheduling agreement (`EKKO-BSTYP = L`, `RESWK` = sending plant). The system does not create orders; there must be an agreement item for every label material. |
| Mixed pallet | Pallet holding boxes of different materials / batches. Cannot be scanned if its boxes fall into different scheduling agreements (`ZUBSD_CL043`). |
| Packaging | Packaging material in `NLCC` deliveries. Sent with a separate sales order, delivery, goods issue and purchase order (`ZUBSD_CL044`). |

## 3. End-to-end flow

```mermaid
flowchart TD
  A["ZMM246 PDA: BİM + label scanning<br/>311 → virtual storage location, block · status 10"] --> D["PDA Kaydet / ZSD153 Aktar<br/>scheduling agreement 20 → delivery 30 → plate 50 → picking 60"]
  D --> H["Goods issue 641 / 643 · status 70<br/>block removed"]
  H --> I["Invoice → import invoice<br/>→ customs → inbound delivery"]
  H --> P["Packaging chain (NLCC)<br/>screen 400 / Ambalaj Gönder"]
  I --> J["ZSD153 Mal Girişi mode<br/>101 · status 80"]
  P --> J
```

## 4. Process steps

### 4.1 Scanning (`ZMM246`, `SAPLZUBSD_FG046`)

1. **Screen 200:** sending / receiving plant and storage locations; checked against `T001W` and `T001L`. The user – plant authorisation is checked not here but on save (`ZUBSD001`).
2. **Screen 100:** a BİM is opened with *Yeni* and locked with `ENQUEUE_EZUBSD_T294`. If an existing BİM is scanned, the four location fields must match (`ZUBSD153_001 024`).
3. **Label checks** (message class `ZUBSD153_001`):

| Check | Message |
|-------|---------|
| Label not in `ZUBMM_T001` | `035` |
| Box of a pallet scanned on its own / pallet has no boxes / on a pallet without supplier, box total ≠ pallet quantity | `049` / `059` / `048` |
| Label in another open BİM | `031` |
| WM: storage unit (LE) not in the sending storage location / quant quantity differs | `033` / `047` |
| MM storage location: label still in a WM storage location | `067` |
| `MCHB-CLABS` (sending + virtual storage location) insufficient | `036` |
| No sending → receiving plant scheduling agreement | `037` |
| Label blocked | `034` |
| FIFO (`ZUBSD_T327-CHECK_FIFO`) | `ZUBWM 127`, `ZUBWM 009` |
| Mixed pallet falls into different scheduling agreements | `ZUBSD_CL043` message |

4. **Adding:** per box `BAPI_GOODSMVT_CREATE` 311 (sending storage location → `ZUBSD_T315` virtual storage location), `T293` row, `BLKAJ = X`. Scanning the same label again removes it after confirmation (reverse 311, row deleted, block removed).

### 4.2 Document chain (PDA *Kaydet* (Save) / `ZSD153` *Aktar* (Transfer), `ZUBSD_P125`)

The PDA runs the cockpit's *Aktar* logic in the same session with `PERFORM f_remote_call_rf_save IN PROGRAM zubsd_p125`. If the chain stops at a step, running it again continues from where it stopped.

| Step | Program / BAPI | Result |
|------|----------------|--------|
| Pre-check | `ZUBSD_T287` sending plant record | `003` if missing |
| Route / plate / driver | `ZUBSD_FG046_003`: `ZUBSD_T324` list (screen 500) or manual entry (600) | `T294-PLATE/DRIVER/ROUTE`; `055` if nothing selected |
| Pallet count | `ZUBSD_FG046_004`, if `ZUBSD_T327-GET_PALLET` is set | `T294-PALLET_COUNT` |
| Scheduling agreement | `ZI_UBSD_CDS_017`, per material; `ZUBSD_CL043=>CHECK_PALLET_SA_DIFF` | 20; `030` if no agreement |
| Delivery | `BAPI_OUTB_DELIVERY_CREATE_STO`, `SHIP_POINT` = sending plant; sales unit `ZUBSD_T021` + `MVKE-VRKME`; item storage location set to the sending storage location; kanban within the same country | 30; `T294/T293-VBELN` |
| Plate / driver / route | `ZUBSD_FG046_002` (VL02N BDC → `LIKP-ZZSIGNI` / `ZZEXTI1`), route `BAPI_OUTB_DELIVERY_CHANGE` | 50; error `005` |
| Picking | `SUBMIT ZUBSD_P174` per delivery; check `ZUBWM_T002-CEKME` | 60; error `013` / `004` / `015` |
| Pallet count distribution | `WS_DELIVERY_UPDATE_2` (`ANZPK`) | |
| Goods issue | `WS_DELIVERY_UPDATE_2` (`WABUC`), `MSEG` 641 / 643 check; label location set to the receiving plant (`ZUBWM_CL011`), block removed | 70; error `020` / `021` |

If the PDA run exceeds 240 seconds, `ZUBSD_FG046_005` opens the *Devam* (Continue) screen (800); it keeps the PDA session from timing out for security reasons.

### 4.3 Packaging (PDA screen 400 / `ZSD153` *Ambalaj Gönder* (Send Packaging))

- Condition: delivery type `NLCC`, packaging material on the delivery (`ZI_UBSD_CDS_025`), goods issue complete. On the PDA it appears automatically after save; in the cockpit `ZUBSD_FG046_001` opens a popup on a status 70 / 80 row.
- Once confirmed, the quantities are written to `ZUBSD_T308`. `ZUBSD_CL044=>SAVE_PACKING`: packaging sales order → `BAPI_OUTB_DELIVERY_CREATE_SLS` (storage location `ZUBSD_T309`, otherwise `9002`) → plate copy → picking → goods issue → purchase order.
- Packaging statuses: 10 order, 20 delivery, 30 picking, 40 goods issue, 50 PO, 60 goods receipt. If complete, `039`.

### 4.4 Goods receipt (`ZSD153` *Mal Girişi* (Goods Receipt) mode, `ZUBSD_CL045`)

Opened with the receiving plant. The list shows two chains per BİM:

| Chain | CDS | Steps |
|-------|-----|-------|
| Delivery | `ZI_UBSD_CDS_024` | 10 goods issue → 20 invoice → 30 import invoice (`ZDT_T002`) → 40 customs (`ZDT_T004`) → 50 inbound delivery → 60 goods receipt |
| Packaging | `ZI_UBSD_CDS_029` | 10 order → 20 import invoice → 30 customs → 40 inbound delivery → 50 goods receipt |

*Mal Girişi* button: goods issue must be complete (`021`); for an import delivery the inbound delivery is mandatory (`045`) and the receipt is posted against it. `BAPI_GOODSMVT_CREATE` 101; the storage location is the scheduling agreement item storage location, otherwise `T294-ALICI_DEPO`. Packaging receipt goes to the `ZUBSD_T311` storage location (otherwise `9002`). The invoice is created outside this program after goods issue; it is planned to be brought into the program later. `EKPO-WABWE` and `MKPF-ZZPLKA` are updated directly. This mode does not write `T294-ZZSTATUS`; 80 is calculated in the cockpit list.

### 4.5 Delivery note, reversal, other buttons (`ZSD153`)

| Button | Precondition | Action | Status |
|--------|--------------|--------|--------|
| İrsaliyeyi Yazdır (Print Delivery Note) | `NAST` with WE partner on the delivery | `SD70AV2A`; only `ZL30` for plants in `TVARVC ZUBSD_P125_ZL30_WERKS` | – (`069` no record) |
| Mal Hareketi Ters Kayıt (Reverse Goods Movement) | No goods receipt (`028`), packaging not started (`041`) | `WS_REVERSE_GOODS_ISSUE` (VL09), label location reset, block set again | 60 |
| İndirme (Unloading) | No goods issue | `SUBMIT ZUBSD_P174` (`P_REV`) | 50 |
| Teslimat Belgesi Sil (Delete Delivery Document) | Picking reversed (`018`) | `BAPI_OUTB_DELIVERY_CHANGE` (`DLV_DEL`), kanban reversed; scheduling agreement not touched | 20 |
| TP Bloke (Block Scheduling Agreement) | – | Toggle `LOEKZ = S` on the sending plant's scheduling agreement items (`BAPI_SAG_CHANGE`) | – |
| Bloke Et/Kaldır (Block/Unblock) (sub-list) | – | Inverts the `BLKAJ` value of the selected labels | – |

PDA *İptal* (Cancel) runs the sequence reversal → unloading → delivery deletion automatically (`f_remote_call_rf_cancel`). If the virtual storage location is active (`ZUBSD_T315`), the stock is taken back from it after cancellation.

**Delivery note:** Turkish locations use the GİB e-Waybill (e-İrsaliye), so the delivery note is not printed from the system. Locations abroad must print it both ways: automatically after the PDA *Kaydet* and with *İrsaliyeyi Yazdır*. The automatic PDA printing does not work at present (R2); the button is the workaround.

## 5. Statuses

Domain `ZUBMM_DM204`. Buttons write `T294-ZZSTATUS`, but the cockpit **recalculates the status from the documents on every read**; the stored value only restricts the buttons (*Aktar* does not work at 70 / 80).

| Status | Meaning | Cockpit calculation |
|--------|---------|---------------------|
| 10 | Label scanned | No scheduling agreement assigned |
| 20 | Scheduling agreement assigned | No delivery |
| 30 | Delivery created | Plate and driver empty |
| 50 | Plate recorded | `KOSTK ≠ C` |
| 60 | Picking done | `WBSTK ≠ C` |
| 70 | Goods issue | 641 / 643 document exists |
| 80 | Goods receipt | `ZUBSD_CL045` delivery status 60 |

40 is not used.

## 6. External components

| Component | Description |
|-----------|-------------|
| `ZUBSD_P174` | Label-based picking / unloading. The cockpit calls it with `SUBMIT` and reads the result from ABAP memory (`ZUBSD_P174_RET`) and `ZUBWM_T002`. |
| VL02N BDC | Plate / driver are written with `ZUBSD_FG046_002`. The `ZUBSD_T328` change check is bypassed for the BDC with memory ID `ZSD153_AUTH_BYPASS`. |
| Foreign trade | Import invoice `ZDT_T002`, customs declaration `ZDT_T004`; created outside these programs. |
| `SD70AV2A` | Delivery note output. |

## 7. Maintenance tables and parameters

| Table | Maintenance | Key | Content | If missing |
|-------|-------------|-----|---------|------------|
| `ZUBSD_T287` | `ZSD230` › `ZUBSD_V287` | Sending plant | Purchasing org. / group, shipping type, plate, driver | *Aktar* does not start (`003`) |
| `ZUBSD_T324` | `ZUBSD_V324` | Sending / receiving plant + storage location, counter | Plate, driver, route | Stops unless the user enters them manually (`055`) |
| `ZUBSD_T327` | `ZUBSD_V327` | Sending plant + storage location | Pallet count prompt, FIFO check | No prompt / check |
| `ZUBSD_T315` | `ZUBSD_V315` | Sending plant + storage location | Virtual storage location | 311 silently skipped (R5) |
| `ZUBSD_T309` | `ZUBSD_V309` | Sending plant + storage location | Packaging issue storage location | `9002` |
| `ZUBSD_T311` | `ZUBSD_V311` | Receiving plant + storage location | Packaging goods receipt storage location | `9002` |
| `ZUBSD_T328` | `ZUBSD_V328` | User | Authorisation to manually change a delivery linked to a BİM | VL02N change blocked (`060`) |
| `ZUBSD_T088` | To be confirmed | Driver | Driver list | Manual driver entry not possible in plant 5101 (`056`) |
| `ZUBSD_T021` | – | Plant + line code | Sales organisation | Delivery created in base unit of measure |
| `TVARVC ZUBSD_P125_ZL30_WERKS` | STVARV | Plant list | Only `ZL30` on the delivery note | The delivery's WE output type is used |

Transaction tables: `ZUBSD_T294` (BİM header), `ZUBSD_T293` (BİM labels), `ZUBSD_T308` (packaging quantities). Field lists: [TABLOLAR.md](../objeler/TABLOLAR.md).

## 8. Rollout to a new location

**Maintenance and settings:**

1. `ZSD230`: sending plant record.
2. Create the virtual storage location in `T001L` and enter it in `ZUBSD_T315`.
3. `ZUBSD_T324` (route / plate / driver), optionally `ZUBSD_T327`.
4. Sending → receiving plant scheduling agreements (every material).
5. Packaging: `ZUBSD_T309`, `ZUBSD_T311`, packaging material master data, `NLCC` delivery type.
6. On the receiving side: invoice / import invoice / customs / inbound delivery process.
7. Users: `ZUBSD001` (`WERKS`), `ZUBWM_T001` for the PDA, `LRF_WKQU` for FIFO.
8. Delivery note output determination; `TVARVC ZUBSD_P125_ZL30_WERKS` if needed.
9. Authorisations: `ZMM246`, `ZSD153`, `ZSD230`.

**Blockers that may require code changes:**

| # | Object | Issue |
|---|--------|-------|
| E1 | `ZUBSD_P125` › `CREATE_DELIVERY` | `SHIP_POINT` = sending plant; no delivery if the shipping point code differs from the plant code. |
| E2 | `ZUBSD_CL044`, `ZUBSD_CL045` | Hard-coded `9002` if the packaging storage location is not maintained. |
| E3 | `ZCL_SD_SALESORDER=>C_LFART` | Packaging only for delivery type `NLCC`. |
| E4 | `ZUBSD_FG046` screen 600 | For plant `5101` the driver must be in `ZUBSD_T088`. |
| E5 | `ZUBSD_P125` › `set_data_for_230` | `ZUBSD_T287` record mandatory although no order is created. |

Detailed checklist (Turkish): [kurgu section 7](../01-kurgu.md#7-yeni-lokasyonda-devreye-alma).

## 9. Transactions

| Transaction | Program | Purpose |
|-------------|---------|---------|
| `ZMM246` | `SAPLZUBSD_FG046` | PDA: BİM, label scanning, save, cancel, packaging |
| `ZSD153` | `ZUBSD_P125` | Shipment order cockpit and goods receipt mode |
| `ZSD230` | `SAPLZUBSD_V287` | Sending plant settings (`ZUBSD_T287`) |

## 10. Troubleshooting

Unless stated otherwise, messages are from class `ZUBSD153_001`.

| Symptom | Message | Likely cause and check |
|---------|---------|------------------------|
| ZSD153 list does not open | `042` / `043` / `044` | Sending plant empty / does not exist / no `ZUBSD001` authorisation |
| PDA screen 200 rejects entry | TEXT-006 | Plant not in `T001W`, or storage location not defined in that plant |
| Existing BİM does not open | `024` | The four values on screen 200 differ from those of the BİM |
| Label cannot be scanned | `035`, `031`, `034`, `036`, `037` | Label does not exist / in another open BİM / blocked / insufficient stock / no scheduling agreement |
| Pallet cannot be scanned | `049`, `059`, `048`, mixed pallet message | Box scanned (scan the pallet) / pallet empty / quantity mismatch / boxes fall into different agreements |
| FIFO error | `ZUBWM 127`, `ZUBWM 009` | Older stock exists / user has no `LRF_WKQU` record |
| Scan successful but stock still in sending storage location | – | No `ZUBSD_T315` record (R5) |
| *Aktar* stops immediately | `003` | No sending plant record in `ZSD230` |
| Route selection does not appear / stops | `050`, `055` | No `ZUBSD_T324` record, and nothing entered manually |
| Manual driver rejected | `051`–`054`, `056` | Field empty / route not in `TVRO` / in 5101 driver not in `ZUBSD_T088` |
| Delivery not created | `030`, `032`, BAPI messages | No scheduling agreement item; shipping point = plant (E1); unit of measure |
| Stuck at 30 | `005` | VL02N BDC could not write (lock, `ZUBSD_T328`) |
| Stuck at 50 | `013` / `004` / `015` | `ZUBSD_P174` could not pick / label in another open delivery |
| Goods issue fails | `020` / `021` | Stock, period; with partial success the status does not become 70 (R6) |
| Successful PDA save looks like an error | `025` / `026` | R4; check the BİM's actual status in ZSD153 |
| Packaging screen does not appear | – | Delivery not `NLCC`, no packaging material, or goods issue not complete (no message on the PDA, R13) |
| Mal Girişi rejected | `021`, `045` | Goods issue not complete / no inbound delivery for an import delivery |
| Reversal rejected | `028`, `041` | Goods receipt already posted / packaging process started |
| Delivery not deleted | `018` | Run *İndirme* first |
| Delivery note does not open | `069` | No `NAST` record with WE partner on the delivery |
| No delivery note after PDA save abroad | – | Known defect (R2); print with ZSD153 *İrsaliyeyi Yazdır* |

## 11. Known risks

| # | Finding |
|---|---------|
| R1 | `EKPO-WABWE` and `MKPF-ZZPLKA` are written with a direct `UPDATE`. |
| R2 | **Defect:** abroad, the delivery note must print after the PDA *Kaydet* but does not (form FM name empty, wrong document number passed); the code contains `BREAK tbasaraner`. Code fix required; workaround *İrsaliyeyi Yazdır*. |
| R3 | `DEQUEUE_ALL` in the PDA save may release the BİM lock. |
| R4 | The PDA *Kaydet* / *İptal* result may be evaluated incorrectly. |
| R5 | Without `ZUBSD_T315`, 311 is silently skipped; separate commit per box. |
| R6 | With partial success at goods issue, the status does not become 70 and the block is not removed. |
| R7 | Mal Girişi mode does not write the `T294` status. |
| R8 | `ZUBSD_T287` is mandatory although no order is created. |
| R9 | *TP Bloke* lists without filtering by receiving plant / BİM. |
| R10 | In the open BİM check, a deleted delivery may wrongly count as "closed". |
| R11 | *Yeni* writes an empty BİM header on every press. |
| R12 | The scheduling agreement check ignores the open quantity; WM FIFO only within the same batch. |
| R13 | The "packaging not ready" error is not shown on the PDA. |
| R14 | `WAIT UP TO 1 SECONDS` and `SUBMIT`s; runtime at high volume. |

Details (Turkish): [kurgu section 9](../01-kurgu.md#9-riskler-ve-bulgular).

## 12. Technical documents (Turkish)

- [01-kurgu.md](../01-kurgu.md) – design, statuses, blockers, risks, open points
- [ZUBSD_P125.md](../objeler/ZUBSD_P125.md) – ZSD153 cockpit and goods receipt mode
- [ZUBSD_FG046.md](../objeler/ZUBSD_FG046.md) – ZMM246 PDA screens
- [TABLOLAR.md](../objeler/TABLOLAR.md) – tables
- User side: [CrossCompany-User-Guide.md](CrossCompany-User-Guide.md)
