# Dime! P&L Summary: User Guide

This skill:
1. Saves your Dime! Confirmation Notes from Gmail to Google Drive **automatically every day**
2. Gives you your own web page that unlocks the PDFs and works out your profit and loss
3. Makes an Excel file, which Claude can analyse for you

**Works with:** Claude Desktop, Cowork and Claude.ai, on Windows or Mac. Phones may work too, but the Gmail setup is easiest on a computer.
You only need one file, `dime-pnl.skill`. There is nothing else to install.

---

## Step 1: Install the skill (once)

**Settings › Plugins** → add/upload → choose `dime-pnl.skill` → check that **Dime pnl** is turned on → open a new chat

**To update to a new version:** Settings › Plugins → **•••** next to Dime pnl → remove → upload the new `.skill` file → **open a new chat**

---

## Step 2: Save notes from Gmail automatically (once, about 5 minutes)

Tell Claude:
> Set up Dime

Claude gives you the code. On Windows with Claude Desktop, it can copy the code and open Google Apps Script for you. Otherwise, copy the code yourself and open https://script.new. Then:
1. Check at the top right that you're in the Gmail account that receives Dime emails
2. Click in the code area, then select all, paste and save (**Ctrl+A**, **Ctrl+V**, **Ctrl+S**; on a Mac use **Cmd**)
3. Choose the **setup** function in the top bar → press **▶ Run**
4. Press **Review permissions** → choose your account
   - If you see *"Google hasn't verified this app"*, press **Advanced** → **Go to … (unsafe)**.
     This appears because it's a script you created in your own account. It doesn't send your data anywhere else.
   - Press **Allow**
5. Wait until `Setup complete` appears at the bottom. That's it.
   - If it says `Almost out of time`, you have a lot of emails: choose **saveDimePdfs** → Run again until you see `Emails found: …`

Your files are in the Google Drive folder **Dime Confirmation Notes**. New ones arrive every day at around 2 a.m.
**To stop:** open the same project at script.google.com, choose the `removeTriggers` function → Run

---

## Step 3: Download the files

Google Drive → right-click the **Dime Confirmation Notes** folder → **Download** (you get a .zip file; **no need to extract it**)

---

## Step 4: Make your summary

Tell Claude:
> Summarise my Dime profit and loss

The first time, Claude creates a page called **Dime! P&L Summary** in your own Claude account and gives you the link. **Bookmark it.** You use the same link every time.

On the page:
1. Press **.zip file** and choose your download (or **Folder** if you already extracted it)
2. Type the PDF password → press **Create summary**
3. Press **Download Excel**

The **ไทย / English** button changes the language of the page and the Excel file.

The page belongs to you, and only you can open it. Your files and password stay in your browser. They aren't sent to Claude, and the page doesn't keep them.

---

## Step 5: Ask Claude about it

Upload the Excel file in a chat and ask, for example, *"How much did I invest, and what % did I make?"* or *"Analyse my trades"*. The figures go up to the last date in the file.

**Excel file:** `Dime_Trades_PnL_<date>_EN.xlsx` (or `_TH.xlsx`)
- **Summary** sheet: totals per stock and realized profit/loss after fees and VAT. Type current prices into the yellow cells for stocks you still hold.
- **Trades** sheet: every trade, with the name of the file it came from

---

## Every month, or after new trades

**When new trades show up:** Dime sends the confirmation note in the evening of the next business day after you trade. The script saves new notes to Google Drive at about 2 a.m., so each note is in Drive by the next morning. For example, Monday's trade is emailed on Tuesday evening and is in Drive on Wednesday morning. Holidays can delay Dime's email.
To include a trade sooner, wait for its email, open your Apps Script project, choose **saveDimePdfs** and press **Run**, then download the folder again.

New files reach Google Drive by themselves → download the folder again (Step 3) → open your bookmarked page → choose the file and type the password → download the new Excel. It covers your whole history.

---

## If something doesn't work

- **The page won't open:** sign in to the same Claude account you made it with.
- **You lost the link:** ask Claude *"Open my Dime page"*.
- **There's no Download Excel button:** ask Claude to turn on downloads for your page. Until then, **Copy trades table** lets you paste the trades into Excel.
- **Claude can't create the page:** on a Windows computer with Claude Desktop, Claude can use pop-up windows instead. One asks for your files (**.zip file** or **Folder**) and one asks for the PDF password. This needs Python, and Claude asks before installing it. Unlocked copies are then kept in `%USERPROFILE%\DimePnL\Unlocked`; don't move them anywhere shared.

---

## Good to know

- Never type your PDF password in the Claude chat, only on the page or in the pop-up window.
- Trades from the last one or two business days may not be included yet (see above).
- Not included: dividends, currency exchange costs, and small US market fees that the notes don't show.
- The analysis describes your past trades. It is not investment advice.
