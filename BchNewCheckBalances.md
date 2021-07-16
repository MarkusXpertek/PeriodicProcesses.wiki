# BchNewCheckBalances

*    The program will check all transaction records created within TrnMain for a processing date
*    range to ensure that the net balance of each transaction is zero.
*    if not in balance - use transaction type BER or BERC and generate a balancing transaction
*    File WrkDailyTransaction is also upated
*    Does not require TP

1. gets deprication and UFC GLAccounts per product

2. get Transactions 
    - gets transactions with structure in ifstructure, balanceIndicator false, effectivedate smaller equal than ifthisrundate, and postDate smaller equal ifthisrundate

3. update WrkDailyTransaction

4. Build the WrkDailyTransaction file

6. check balances by link

7. goSub - LLinkChange
	1. Add 'account out of balance' warning
	2. get related deal informaition
	3. goSub -  LPostTran
		1. create new transaction to balance account and Post Transaction to suspense account
		2. If total amaunt was <0 TransactionType "BER" else type is "BERC"
		3. Add the new posting and add it to WrkDailyTransaction
		4. goSub - UpdWrkBalPeriod
			1. Find and update or create the transaction Period record
	
	4. Update Records as balanced
8. Save last balance date for next run
9. That's all folks