# First Test: Palomar Tejedor, Aroa

- Notebook: 4.93 M€: prices in cents and 999 quantities not corrected (6.5).
- Q1: (a) OK. (b) Right line; a «typo» is not the reason: 350.00 is the same price in cents. (c) Return OK; the 999 line goes: its real quantity is unknown. (Ex. 6.2, 6.5)
- Q2: right idea of size, but 350 is a price in cents, not an expensive product. (Ex. 6.5, 6.6)
- Q3: (a) OK. (b) validate does not combine rows: it stops with an error, because store_id is not unique. (Ex. 6.3)
- Q4: there is no NaN: groupby drops the rows with an empty key, so online revenue disappears without warning. (Ex. 6.3)
