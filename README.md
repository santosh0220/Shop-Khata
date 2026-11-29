# 🛒 Shop Khata

A simple **billing, stock, khata and staff salary app** for small shops. It runs in the web browser on a Windows PC, Android phone, iPhone or tablet, and saves all data in **your own Google Sheet**.

---

## ✨ What it can do

| Area | Features |
|---|---|
| 🧾 Billing | Barcode scan (USB scanner or camera), beep, flashlight on supported phones, discounts, cash / UPI / part payment / udhar |
| 📦 Products | Add by barcode, create barcodes, print labels, add stock, change price, ₹ or % discount, low stock warning |
| 🖨️ Printing | Thermal 80mm, thermal 58mm or A4, with a bill number barcode |
| ↩️ Returns | Find a bill by scanning it, return items, stock is added back |
| 📒 Khata | Customer and supplier udhar / jama, history, WhatsApp reminder |
| 📊 Report | Date filter, products sold, profit, cash and UPI, staff-wise sales |
| 👥 Staff | Separate login for each person |
| 💰 Salary | Attendance, paid and unpaid leave, holidays, weekly off, monthly salary |

---

## 🧩 How it works

```mermaid
flowchart TD
    A[Owner and staff] --> B[Shop Khata web app<br>index.html]
    B <--> C[Google Apps Script<br>Code.gs]
    C <--> D[(Your Google Sheet)]
```

**Internet is required.** If the internet is off, bills cannot be saved.

---

## 👤 Who can do what

| Task | Owner | Staff |
|---|:---:|:---:|
| Billing and sales return | ✅ | ✅ |
| Add new product and stock | ✅ | ✅ |
| Khata entries | ✅ | ✅ |
| Change price, purchase price, discount | ✅ | ❌ |
| Edit or delete a product | ✅ | ❌ |
| Report, salary, staff, settings | ✅ | ❌ |

---

# 📖 Shopkeeper guide

## 1. Log in
1. Open the app link in your browser.
2. Enter your **Login ID** and **Password**, then tap **Log in**.
3. Change your first password in the **Password** tab.

On a phone, use **Add to Home screen** in the browser menu to open it like an app.

## 2. First-time setup (owner)
1. **Settings:** enter shop name, address and phone. Turn GST on only if you need it.
2. **Staff:** create a separate ID and password for each person.
3. **Products:** add your items.
4. Make one test bill and one test return.

## 3. Add a product
1. Open **Products**.
2. Scan the barcode on the box.
3. **New barcode:** enter name, price, stock and other details, then **Save product**.
4. **No barcode:** tap **+ New product without barcode**. A barcode is created when you save.
5. To print stickers, tap **Label** next to the product.

## 4. Add new stock
1. In **Products**, scan the item.
2. Enter the **new quantity only**. Do not enter the total.
3. Owner: change the price or discount only if it is new.
4. Tap **Update**.

## 5. Make a bill
1. Open **Billing**.
2. Scan each item, or type its name.
   - With the camera, move the barcode away for a moment before scanning it again.
   - Use **+** and **−** to change quantity.
   - Tap outside the camera area to close it.
3. Enter an extra bill discount, if any.
4. Choose the payment: **Cash**, **UPI**, **Cash + UPI / Part** or **Full udhar**.
5. If any amount is pending, select the customer or tap **+ New customer**.
6. Choose the paper size.
7. Tap **Save and print bill** or **Save without print**.

### Item missing while billing?
- **Product not found:** the add form opens. Fill it and tap **Save and add to bill**.
- **Item without barcode:** tap **+ Add missing product**.
- **Stock finished:** tap **+ Stock** under the item.

### If saving fails
Check the internet and tap **Retry saving bill**. Do not make the same bill again. If you are unsure, check the owner's **Report** first.

## 6. Sales return
1. Open **Return**.
2. Scan the barcode printed on the bill, or type the bill number.
3. Enter the quantity returned.
4. Choose cash or UPI for any refund, then tap **Save return**.

Pending money on that bill is reduced first. The screen shows how much to give back.

## 7. Khata (udhar and jama)
1. Open **Khata** and select a customer or supplier.
2. Enter the amount and a note.
3. Tap **You gave (udhar)** or **You got (jama)**.
4. Tap **WhatsApp reminder** to prepare a message to a customer who has to pay.

## 8. Report (owner)
1. Open **Report**.
2. Choose **From** and **To** dates, or tap **Today** or **This month**.
3. See money received, sales, returns, profit, staff-wise totals and products sold.
4. Search by bill number, product or staff.

**Profit** means net sales minus purchase price. Rent, salary and GST are not deducted. Enter purchase prices correctly.

## 9. Attendance and salary (owner)
1. Open **Salary** and select a date.
2. Mark each staff member: Present, Half day, Paid leave, Unpaid leave, Absent or Weekly off. Tap **Save attendance**.
3. In **Salary settings**, enter monthly salary, paid leave allowed and weekly off.
4. Add holidays at the bottom.

**Formula:** Payable = Salary − (Salary ÷ days in month × cut days)

| Cut from salary | Not cut |
|---|---|
| Unpaid leave, absent, half of each half day, extra paid leave | Present, holiday, weekly off, allowed paid leave |

⚠️ Days that are not marked are **not cut**. Mark every day before paying.

---

# ⚙️ Installation

## Files
| File | Where it goes |
|---|---|
| `index.html` | Web hosting |
| `Code.gs` | Google Apps Script |
| `README.md` | This guide |

## Steps
1. Create a Google Sheet. **Do not share it with staff.**
2. Open **Extensions → Apps Script**, paste `Code.gs` and save.
3. Run the **setup** function and allow permissions. Copy the owner password from the **Execution log**. The Login ID is `owner`.
4. **Deploy → New deployment → Web app**. Set **Execute as: Me** and **Who has access: Anyone**.
5. Copy the web app URL ending in `/exec`.
6. In `index.html`, replace `PASTE_YOUR_WEB_APP_URL_HERE` with your URL.
7. Upload `index.html` to a web host and open the link.

> **Hosting note:** GitHub Pages is useful for testing, but its [rules](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits) do not allow it as free hosting for an online business or for sensitive transactions such as passwords. For daily shop use, choose another host and check its terms.

## Updating
1. Back up the sheet: **File → Make a copy**.
2. Paste the new `Code.gs` and save.
3. **Deploy → Manage deployments → Edit → Version: New version → Deploy**.
4. Put your URL in the new `index.html` and upload it.

---

# 🔐 Keep your data safe
- Use strong passwords. Give each person a separate ID.
- Block a staff member's login in the **Staff** tab when they leave.
- Never put passwords in this repository.
- Do not rename, sort or rearrange the Sheet tabs or columns.
- Make a backup copy every week, or daily if you bill a lot.
- Change the script URL in **Settings** only to your own script. Your password is sent to that address.

---

# 🛠️ Common problems

| Problem | Solution |
|---|---|
| "Setup needed" or the URL screen | Add your `/exec` URL in `index.html` |
| "Update the Google script first" or "Unknown action" | Deploy a **new version** of `Code.gs` |
| "Wrong ID or password" | Check both. After 5 wrong tries, wait 15 minutes |
| "Please log in again" | Log in again. A login lasts up to 6 hours |
| Camera does not open | Allow camera permission in the browser |
| Flashlight does not work | Your phone or browser may not support it |
| USB scanner does not add items | Set the scanner to send **Enter** after each scan |
| Old screen after update | Refresh with **Ctrl+F5**, or close and reopen the tab |
| 404 page | Check the link and your hosting settings |

---

# 📌 Current limits
- No offline mode.
- No supplier purchase bills or report file download.
- No salary advance, overtime, bonus or mid-month joining.
- Paid leave does not carry forward. Changing a salary also changes how past months are shown.
- GST bills show equal CGST and SGST, without IGST or HSN codes. Ask your accountant before using them as tax invoices.
- The app becomes slower as the Sheet grows. Yearly archiving is not built yet.

---

Made by [santosh0220](https://github.com/santosh0220)
