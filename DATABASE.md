# View vs Stored proc

**A stored procedure:**
* accepts parameters
* can NOT be used as building block in a larger query
* can contain several statements, loops, IF ELSE, etc.
* can perform modifications to one or several tables

**A view:**
* does NOT accept parameters
* can be used as building block in a larger query
* can contain only one single SELECT query
* can NOT perform modifications to any table

# Tables in securitymaster
* watchlistsymbolmapping
* watchlist
* Users
* Symbolanalytics
* historicaldates
* live_symbol
* symbolshistorical
* historybuysellrating
* buysellratingchangehistory
* indices_symbol
* equitiesfundamental
* assets

# non snp symbols
select * from equitiesfundamental eq left join snpsymbols snp
on eq.symbol=snp.symbol and snp.symbol is null;

