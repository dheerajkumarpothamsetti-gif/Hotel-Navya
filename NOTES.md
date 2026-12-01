# Hotel Navya app - progress notes (2 Dec 2026)

Live: https://dheerajkumarpothamsetti-gif.github.io/Hotel-Navya/  (GitHub Pages, branch main, single file index.html)
Data: Supabase (5 tables, SQL already run - one-time). No login.

## Done
- Order form (3 steps), extras + transport, order-taken popup, WhatsApp confirmation
- Credits (catering + regular customers, cross-section balance note)
- Billing: Breakfast / Lunch groups, sub-headings on one page, credit picker, receipt printing (isolated print frame; Ctrl+P prints open bill only)
- Kitchen: totals = quantity only; new Prep sheet (tick boxes, orders by time) + Full sheet option
- Plain font for numbers; orange/black/yellow theme
- Menu version DVER=5 (bump it when changing the default billing menu in code)

## Ideas for next time
- Menu/price changes the owner sends (edit in code, bump DVER)
- Printer: 80mm USB from laptop, or 58mm Bluetooth + RawBT on phones; set paper width in Settings > Bill & GST
- Credit limit warning, remove test orders/bills, add P1-P4 to backups
