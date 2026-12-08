# First Test: Batista Lopes, João Victor

- Notebook: Very detailed notebook.
- Q1: (a) drop_duplicates removes only 1 line: of two identical lines it keeps one. (b) Right line; the reason: 350.00 is the same price in cents, not just an outlier. (c) Keep the -1 line and say why: it is a return. The 999 line goes: its real quantity is unknown. (Ex. 6.2, 6.5)
- Q2: good idea of size for the 999 lines; compare one with a normal line and with a copy, and add the prices in cents. (Ex. 6.5, 6.6)
- Q3: (a) OK. (b) validate does not just flag: it stops with an error before merging. (Ex. 6.3)
- Q4: groupby drops the rows with an empty key, so online revenue disappears without warning; it does not produce NaN. (Ex. 6.3)
