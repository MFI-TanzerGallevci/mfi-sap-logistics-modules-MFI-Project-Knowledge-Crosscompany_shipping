# Cross-Company Shipping – User Guide

**Process:** Shipment and goods receipt between plants with a shipment order · **Version:** 10.12.2026, final

> This guide is for users who work in the cross-company shipping process on the shop floor and in the office. Everyone should read sections 1–3; then go to the section for your role.

| Your role | Section |
|-----------|---------|
| Sending warehouse operator (handheld) | 4. Scanning labels into a shipment order (`ZMM246`) |
| Shipping supervisor | 5. Shipment order cockpit (`ZSD153`) |
| Receiving plant goods receipt clerk | 6. Goods receipt (`ZSD153` › Mal Girişi) |
| Key user | 7. Maintenance (`ZSD230` and others) |

## 1. The process in brief

```mermaid
flowchart LR
  A["Label scan<br/>with handheld"] --> B["Kaydet (Save):<br/>delivery, plate,<br/>picking"] --> C["Goods issue"] --> D["Packaging<br/>(if any)"] --> E["Invoice, customs,<br/>inbound delivery"] --> F["Goods receipt<br/>(receiving plant)"]
```

1. In the sending storage location, boxes and pallets are scanned with the handheld into a **shipment order** (BİM No). Scanned goods are reserved for shipment and cannot be used for anything else.
2. When **Kaydet** (Save) is pressed on the handheld, the system creates the delivery, records the plate and driver, picks the labels to the delivery and posts the goods issue. The same can also be done at a desktop with **Aktar** (Transfer) in the `ZSD153` cockpit.
3. If the delivery contains packaging material, the packaging quantities are confirmed and the packaging is sent separately.
4. On the receiving side, once the invoice, import invoice, customs and inbound delivery are complete, **Mal Girişi** (Goods Receipt) is posted.

## 2. Terms you need to know

| Term | Meaning |
|------|---------|
| BİM No (shipment order) | The number that collects the labels that go together in one shipment. It carries one sending and one receiving plant / storage location. |
| Sending / receiving plant (ÜY) | The plant the goods leave from and the plant they go to. In this process the two are different. |
| Label | A box or pallet label. If a pallet is scanned, the boxes on it come with it. |
| Block | A scanned label is blocked because it is reserved for shipment; the block is lifted when the goods issue is posted. |
| Scheduling agreement | The agreement between the sending and the receiving plant. If the material has no scheduling agreement, its label cannot be scanned. |
| Mixed pallet | A pallet containing different materials / batches. It cannot be scanned if its boxes fall under different scheduling agreements. |
| Packaging | Packaging material that goes with the delivery; it is sent with separate documents and its receipt is posted separately at the receiver. |

## 3. Shipment order statuses

Every BİM shows a status in the cockpit. The status is recalculated from the state of the documents each time the screen is refreshed.

| Status | Meaning | Next step |
|--------|---------|-----------|
| 10 | Labels scanned | Kaydet / Aktar |
| 20 | Scheduling agreement linked, no delivery | Press Aktar again; read the red-light message |
| 30 | Delivery created, plate / driver not recorded | Press Aktar again |
| 50 | Plate recorded, picking not complete | Press Aktar again; read the message |
| 60 | Picking complete, no goods issue | Press Aktar again |
| 70 | Goods issue posted | Packaging (if any), delivery note; goods receipt at the receiver |
| 80 | Goods receipt posted | – |

## 4. Sending warehouse operator – Scanning labels into a shipment order (`ZMM246`)

### 4.1 Logging in

On the handheld, open `ZMM246`. Enter **Gönderen ÜY** (sending plant), **Alıcı ÜY** (receiving plant), **Gönderen Depo** (sending storage location) and **Alıcı Depo** (receiving storage location), then press **Devam** (Continue). If the message "Alıcı ya da gönderici üretim yeri hatalı!" ("Receiving or sending plant is incorrect!") appears, check the codes you entered.

### 4.2 Opening a shipment order

- For a new shipment, press **Yeni** (New); a new BİM No appears on the screen.
- To continue a shipment that was left unfinished, scan its BİM No. The four values on the login screen must be the same as that BİM's; if they are not, go back and correct them.

Do not press **Yeni** unnecessarily; each press opens a new, empty shipment order.

### 4.3 Scanning labels

1. Scan the label. If it passes the checks, "İşlem Başarıyla Gerçekleştirildi !" ("Operation completed successfully!") appears and the label is added to the list.
2. For a pallet, scan the **pallet label**; you cannot scan a single box on the pallet on its own.
3. To remove a label you scanned by mistake, **scan the same label again** and confirm.

If a label is rejected, common reasons are:

| Message topic | What to do |
|---------------|------------|
| Label not found | Check that you scanned the label correctly |
| Label is in another open shipment order | Complete that shipment order or remove the label from it |
| Label is blocked | Ask the shipping supervisor |
| Insufficient stock / storage unit (LE) not in the sending storage location | Check that the label is really in the sending storage location |
| No scheduling agreement | There is no sending → receiving scheduling agreement for the material; inform planning |
| FIFO error | There is older stock; ship that first |
| Mixed pallet | The pallet's boxes fall under different scheduling agreements; ask the shipping supervisor |

### 4.4 Saving

After scanning all labels, press **Kaydet**. The system then, in order:

1. Shows the plate / driver / route list. Enter the line number to select one; if it is not in the list, use **Yeni** to enter the plate, driver and route manually.
2. Asks for the **number of pallets** if required (it cannot be 0).
3. Creates the delivery, picks the labels and posts the goods issue. If processing takes a long time, a **Devam** screen appears; press Enter so the handheld does not time out.
4. If the delivery contains packaging, the **packaging screen** appears: check the quantities and press **Kaydet**.
5. The last screen shows the shipment order's documents: order / scheduling agreement, delivery, goods issue.

**Watch out:**

- If saving gives an error, note the message and report it to the shipping supervisor with the BİM No. Sometimes an error message appears even though the process succeeded; have the status checked in the cockpit.
- In Turkish locations the delivery note is issued as an e-Waybill (GİB) and is not printed. In locations abroad the delivery note should print automatically from the handheld after saving; this does not work at present, so the shipping supervisor prints it from the cockpit.

### 4.5 Cancelling

Once the delivery is created, the **İptal** (Cancel) button appears. İptal reverses the goods issue, removes the picking and deletes the delivery. If your location uses a virtual storage location, the stock is taken back from it. It cannot be cancelled if the goods receipt has been posted on the receiving side or the packaging has been sent.

## 5. Shipping supervisor – Shipment order cockpit (`ZSD153`)

### 5.1 Screen

Open `ZSD153`, leave the **Sevk emri** (Shipment order) option selected and enter the **Gönderen ÜY**; optionally filter by BİM No, label, delivery, date, receiving plant and status. The date defaults to today and tomorrow. The **Alan Bakımları** (Field Maintenance) button on the selection screen opens `ZSD230`.

The cockpit has two lists:

- **Upper list:** shipment orders with sending / receiving plant and storage location, documents, plate, status and a message icon.
- **Lower list:** the labels and packaging documents of the selected BİM. Click the order number to open ME23N, or the delivery to open VL03N.

Buttons apply to the **first selected row** in the upper list. If the icon turns red, the process stopped somewhere; click the icon and read the messages.

### 5.2 Aktar

Completes a shipment order that could not be saved on the handheld or was left unfinished. In order, it links the scheduling agreement, creates the delivery, writes the plate / driver / route, picks the labels and posts the goods issue. If it stops at a step, fix the problem and press **Aktar** again; it continues where it stopped. It does not work on a row with status 70 or 80.

### 5.3 Ambalaj Gönder (Send Packaging)

On a row with status 70 / 80 that has packaging, **Ambalaj Gönder** opens a window. Check the quantities and save; the sales order, delivery, goods issue and purchase order for the packaging are created.

### 5.4 İrsaliyeyi Yazdır (Print Delivery Note)

Opens the output screen for the delivery. If there is no output record, the message "kayıt bulunamadı" ("record not found") appears; ask the key user about the output determination.

### 5.5 Reversal

Reversal is done in reverse order:

| Order | Button | When it does not work |
|-------|--------|-----------------------|
| 1 | **Mal Hareketi Ters Kayıt** (Reverse Goods Movement) | If the goods receipt has been posted at the receiver or the packaging has been sent |
| 2 | **İndirme** (Unloading; reverses picking) | If the goods issue is still posted |
| 3 | **Teslimat Belgesi Sil** (Delete Delivery Document) | If picking has not been reversed |

The scheduling agreement is not deleted; only its link to the shipment order is removed.

### 5.6 Other buttons

- **TP Bloke** (Block Scheduling Agreement): lists the scheduling agreement items of the sending plant; blocks or unblocks the ones you select. It is independent of the selected BİM; make sure you select the right scheduling agreement.
- **Bloke Et/Kaldır** (Block/Unblock) (lower list): removes / sets the block on the selected labels.
- **Yenile** (Refresh): reads the list again.

## 6. Receiving plant goods receipt clerk – Goods receipt (`ZSD153` › Mal Girişi)

1. Open `ZSD153`, select the **Mal girişleri** (Goods receipts) option and enter the **Alıcı ÜY**; optionally filter by BİM No and date.
2. The upper list shows the shipment orders; below, the delivery documents are on the left and the packaging documents on the right.
3. For the delivery, the invoice, import invoice, customs and inbound delivery must be completed in that order. The invoice is created outside this program, after goods issue. The packaging also needs the import invoice, customs and inbound delivery.
4. Select the row and press **Mal Girişi**. The goods receipt is posted for the delivery and the packaging; if both are complete, the icon turns green.

If the goods receipt is rejected: the goods issue at the sender is not complete or the inbound delivery has not been created.

## 7. Key user – Maintenance

| Maintenance | What is defined | If missing |
|-------------|-----------------|------------|
| `ZSD230` – Teslimat Yaratma Alan Bakımları (Delivery Creation Field Maintenance) | Purchasing org. / group, shipping type and plate for the sending plant | Aktar / Kaydet does not start |
| Route maintenance (`ZUBSD_V324`) | Plate, driver and route per sending / receiving plant and storage location | The user has to enter them manually every time |
| Number of pallets (`ZUBSD_V327`) | Pallet count prompt and FIFO check per sending plant + storage location | No prompt / check is made |
| Virtual storage location (`ZUBSD_V315`) | Virtual storage location per sending plant + storage location | Scanned goods are not reserved for shipment (and no error is shown) |
| Packaging storage locations (`ZUBSD_V309`, `ZUBSD_V311`) | Issue and receipt storage location for packaging | The fixed storage location `9002` is used |
| Delivery change authorisation (`ZUBSD_V328`) | Users who may manually change a delivery linked to a BİM | Changes are blocked in VL02N |

Also, every material needs a sending → receiving plant **scheduling agreement**.

## 8. Frequently asked questions

**I scan the label and it says "başka bir sevk emrinde" ("in another shipment order").**
The label is in another shipment order whose goods issue has not been posted. Complete that shipment order or remove the label from it (open the same BİM and scan the label again).

**Kaydet gave an error on the handheld; what should I do?**
Give the BİM No to the shipping supervisor. The status is checked in the cockpit and the shipment order is completed from where it stopped with **Aktar**.

**The plate list is empty.**
There is no route maintenance for this sender / receiver. Enter it manually with **Yeni** and tell the key user about the missing maintenance.

**No delivery note was printed.**
In Turkey the delivery note is an e-Waybill and is not printed on paper. Abroad, the handheld's automatic printing does not work at present (known defect); use **İrsaliyeyi Yazdır** in the cockpit.

**The packaging screen did not appear.**
If the delivery has no packaging material, the screen does not appear. If it has and the screen did not appear, do it in the cockpit with **Ambalaj Gönder**.

**The Mal Girişi button does not work at the receiver.**
The invoice, import invoice, customs or inbound delivery is missing. Check in the lower list which step is missing.

**I want to reverse the shipment order completely.**
If the goods receipt has not been posted: **İptal** on the handheld, or in the cockpit, in order, reverse goods movement, unloading and delete delivery.

## 9. Support

- User setup, maintenance and authorisations: your location's SAP key user.
- If an error message cannot be resolved: open a ticket with the SAP SD support team, including a screenshot, BİM No and delivery number.
- Technical details (Turkish): [docs/01-kurgu.md](../01-kurgu.md).
