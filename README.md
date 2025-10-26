select date_trunc ('week',block_date) as date,
initcap(project) as dex,
count (distinct tx_hash) as Trades,
count (distinct taker) as Traders,
sum (amount_usd) as Trading_Volume,
avg (amount_usd) as Average_Trading_Volume
from dex.trades
where token_bought_address = 0xFFFF003a6BAD9b743d658048742935fFFE2b6ED7
or token_sold_address = 0xFFFF003a6BAD9b743d658048742935fFFE2b6ED7
group by 1,2
order by 1 desc# platform
