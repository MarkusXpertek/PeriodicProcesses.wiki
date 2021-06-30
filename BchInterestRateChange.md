## BchInterestRateChange

* Routine to change the Interest rates accordingly

1. Populate ifchangedrates matrix with rate changes
2. Call - CreateRateChangeMatrix
	* Populate changedratematrix with changed rates (RateID and rate %)
	*    from MstInterestRate where the old effevtive date is less than or
	*    equal to system run date and the Process date on MstInterestRate is
	*    equal to the system run date
	1. Select all the rates from the MstInterestRate file
	2. Loop for each rate record
	3. Determine the Latest Old Effective date
	4. if not ncd record
	5. -Check if the Process Date of this record is Today,
	6. -- Ensure the field called "Aplied" is true 
	7. -- Update the record    (Percentage, Currency, OldEffDate, )
	8. -- Populate the Rate Change Matrix
	9. If this is a NCD rate, get the latest interest rate and add to matrix
	10. -Determine the Latest Interest rate
	11. -Latest Interest rate
	12. updaten common block var
3. Call - BchUpdateProductRates
	1. Update all the product floor and ceiling rates
4. Select the Valid Deals to process (by dealcode)
5. Loop for every deal, and change the rates, schedules, arrears, and adjustments for the deal
6. Call the payment calculator for letter generation
7. GoSub - GetInstalmentAmounts
	1. Gets the number of instalments due for a customer 
	2. Select all Instalment records for this deal
	3. if Entry type is "I" and Status is ""
	4. - Add this record into a new array for further processing
	5. - Insert the record into Temporary matrix
	6. Process the matrix
	7. Loop through the matrix
	8. Locate the payment amount
	9. got the counts per amount now sort the array by ascending date again
	10. set PayMatrix


8. Read the deal record
9. Read the product record for GlbCreateTransaction
10. Calculate the new Loan Effective rates for this deal
. Reset the rates from the previous runned deal
. Call - BchCalcNewInterestRate(dealId,newLoanEffRate,newArrEffRate,newCrEffRate,newTaxEffRate,newDealRates,newArrRates,newCrRates,newTaxRates,err)
	*--- Calculates a new Effective rate. Accepts ifchangerates
	1. Read the Deal record
	2.  Populate the Deal rates Multi value before changing it
	3. Populate the Deal Arrear Multi Value
	4. Update the Credit Multi Value
	5. Update the Tax Interest Rates
	6. Set prevailing rates for capped and collared checks
	7. Set original margins for capped and collared checks
	8. Added code for on-line activation where the original loan rate is not set yet
	9. For Arrears account rates - check if we have an audit record
	10. Call BchCalcIndividualInterestRate for Loan, arrears,credit,tax
		* Generic Routine to Calculate a New Effective rate based on CheckInd passed in
		* Populates DealRates and newEffRate as return Values
		* CheckInd is 'LOAN' or 'ARREARS' or 'CREDIT'
		* origLoanMargin is origLoanMargin or origDrMargin or origCrMargin
		1. Assign Global Rate Changed Matrix for internal consumption
		2. Get the correct/latest rate from tmpChangedRates, with the correct currency 
		3. Check the New Loan rate against the product ceiling and floor rates
		4. Check the New Loan rate against the Usury file
		5. Check if this rate is a NCD rate
		6. Check if the NCD expiry date on the deal have been reached
		7. Calculate the new Expiry date of the NCD rate
		8. Check if this rate is a Variable Interest rate\
		9. Calculate the new effective rate for CAPPED Type
		10. Populate return values
		11. Finally Update UnApplied Portion of this Rate Change
		12. Calculate the new effective rate using the original margin
		13. Calculate the variation from the original margin (to be used when changing from 'Fi' to 'Va')
		14. Check if this rate is a Fixed Interest rate
		15. Change the differantial on this deal, and not the loan effective rate
		16. Calculate the Total Effective Rate for this Deal
		17. if the new effective rate is negative then set it to zero

11. Update the Deal Interest Rate Fields
- Update the Loan differential fields
- Update the Arrears differential fields
- Update the Credit differential fields 
- Update the Tax Diff field (not multivalued)
- Update the Statutory fields
- Update the NCD Expiry dates
- Update CAP Field
- Set the Old Loan Effective rate for document generation
12. Get the value of changed rates
13. Create Rate change records in TrnMain for Loan Interest Rate Change
14. GoSub - CreateTransaction
	1.  Check if the transaction status is pending(Effective Date greater than today) or updated(Effective date less or equal than today)
	2. if effectiv date Greater than  this run date set status tp pending
	   - else status is Updated
	3. GoSub - GlbCreateUnsecuredTransaction
		* This is a subroutine to create transactions in TrnMain
		1. assign the reference number type
		2. Initiate posting total to zero
		3. Initialise link
		4. get the transaction currency and compare it to the deal currency
		5. set indicator to do currency conversion
		6. if the period is not set then set it here
		7. Get the deal month for TrnMain File allocation
		8. Retrieve the transaction type from the common block
		9. If the transaction type is for rate change then do an interest rate posting
		10. If the transaction type is not set, then set the abort flag
		11. If the transaction type is set then read the transaction type record from file else set the abort flag
		12. Check if the transaction type abort flag has been set
		13. If the flag has been set then abort transaction creation
		14. assign the charges applicable on the trantype record
		15. Count the amount of postings set in the transaction type
		16. Loop through the postings
		17. Retrieve the source of accounts
		18. If the source is product account
		19. get the product account number position
		20. otherwise default to the suspense account
		21. if the suspense account number is also not found then return an error
		22. If the source is actual account
		23. If the source is charge account
		24. - Find the charge with the transaction type same as this transaction type
		25. - Locate the deal's currency in the charge
		26. If the deal's currency could not be found in the charge's record, then create no transactions for the charge
		27. If the charge record could not be read then no transaction records should be created
		28. Check the type of the system account indicator
		29. If the system account indicator is "Common Block" then loop through each posting in the common block
		30. Set the static transaction fields
		31. Determine how many postings are set in the common block
		32. Loop through each common block posting and create the transaction
		33. Initiate the dynamic transaction fields
		34. Set the dynamic transaction fields
		35. avoid doing postings for zero amounts or null amounts
		36. Get the next transaction key only if processing can go further than this point
		37. If it is the first posting transaction being created then set the transaction link to this transaction key
		38. Do the currency convertion on the amount
		39. the narrative is empty then use the default narrative
		40. - Set the fields in the transaction record to be populated
		41. Add the amount to the posting total
		42. Write the new transaction away to file
		43. set the postings validation variable to zero since postings may be one legged
		44. if the source is product or actual then
		45. - Retrieve the transaction type
		46. - Retrieve the GL account number from the transaction type record
		47. - Retrieve the deal reference
		48. - Retrieve the structure code
		49. - Check what amount to use from the transaction type record
		50. - Check to see if transaction has both capital and tax
		51. -- CASE tranValue = "01"
			Retrieve the capital amount
		    -- CASE tranValue = "02"
			Retrieve the interest amount
	  	    -- CASE tranValue = "03"
			Retrieve the charge amount
		    -- CASE tranValue = "04"
			Retrieve the tax amount
		    -- CASE tranValue = "05"
			Retrieve the finance charges
		    -- CASE tranValue = "06"
			Retrieve the commission
		    -- CASE tranValue = "07"
			Retrieve the total amount
		52. avoid doing postings for zero amounts or null amounts
		53. Get the next transaction key only if processing can go further than this point
		54. If it is the first posting transaction being created then set the transaction link to this transaction key
		55. Check if charge transaction on a transaction type are being posted
		56. If charge transactions on a transaction type are being posted then the same link should be used as the original transaction type postings
		57. own link for tax
		58. if the amount came in as negative then switch it to positive to allow for valid postings
		59. Read record for locking
		60. if debit - Make the amount a debit (positive)
		61. if credit - Make the amount a credit (negative)
		62. Set the Customer Account Type accordingly
		63. Retrieve the reference number
		64. Retrieve the default narrative
		65. Retrieve the post date
		66. Retrieve the effective date
		67. Retrieve the period
		68. Retrieve the status
		69. Populate the transaction record
		70. If currency differs do a currency convertion then update the deal record
		71. if any currency conversions were done that's all there is to do
		72. If the currencies are the same - check for use of a different Nostro account (receipting from multiple bank accounts)
		73. Check that this posting was to a Nostro account and re-route it if necessary
		74. Add the amount to the posting total
		75. determine what balance on the deal record is to be updated based on the "entryType" value
		76. update the deal record
		77. now that all processing is done, update the deal record
		78. check if the facility record has to be updated and process accordingly
	4. if This transaction could not be created. Stop routine
15. Read the deal record
16. Read the product record for GlbCreateTransaction
17. Calculate the new Loan Effective rates for this deal
18. Reset the rates from the previous runned deal
19. Call the new rate calculator
	1. CALL BchCalcNewInterestRate(dealId,newLoanEffRate,newArrEffRate,newCrEffRate,newTaxEffRate,newDealRates,newArrRates,newCrRates,newTaxRates,err)
	2. Calculates a new Effective rate. Accepts ifchangerates
	3. Read the Deal record
	4. Populate the Deal rates Multi value before changing it	
	5. Populate the Deal Arrear Multi Value
	6. Update the Credit Multi Value
	7. Update the Tax Interest Rates
	8. Set prevailing rates for capped and collared checks
	9. Set original margins for capped and collared checks
	10. Added code for on-line activation where the original loan rate is not set yet\
	11. For Arrears account rates - check if we have an audit record
	12. call BchCalcIndividualInterestRate for LOAN EFFECTIVE RATE, ARREAR EFFECTIVE RATE, CREDIT EFFECTIVE RATE, TAX RATE 
	13. GoSub - BchCalcIndividualInterestRate 
		*-- Generic Routine to Calculate a New Effective rate based on CheckInd passed in
		*-- Populates DealRates and newEffRate as return Values
		*-- CheckInd is 'LOAN' or 'ARREARS' or 'CREDIT'
		*-- origLoanMargin is origLoanMargin or origDrMargin or origCrMargin
		1. Assign Global Rate Changed Matrix for internal consumption
		2. Get the correct/latest rate from tmpChangedRates, with the correct currency
		3. Check the New Loan rate against the product ceiling and floor rates
		4. Check the New Loan rate against the Usury file
		5. Check if this rate is a NCD rate
		6. Check if the NCD expiry date on the deal have been reached
		7. Calculate the new Expiry date of the NCD rate
		8. Check if this rate is a Variable Interest rate
		9. Calculate the new effective rate for CAPPED Type
		10. Populate return values
		11. Finally Update UnApplied Portion of this Rate Change
		12. Calculate the new effective rate using the original margin
		13. Calculate the variation from the original margin (to be used when changing from 'Fi' to 'Va')
		14. Check if this rate is a Fixed Interest rate
		15. Change the differantial on this deal, and not the loan effective rate
		16. Calculate the Total Effective Rate for this Deal
		17. if the new effective rate is negative then set it to zero
20. Update the Deal Interest Rate Fields
21. Update the Deal Interest Rate Fields
22. Update the Arrears differential fields
23. Update the Credit differential fields
24. Update the Tax Diff field
25. Update the Statutory fields
26. Update the NCD Expiry dates
27. Update CAP Field
28. Set the Old Loan Effective rate for document generation
29. Get the value of changed rates
30. Create Rate change records in TrnMain for Loan Interest Rate Change
31. Call the generic Transaction creation routine
    GOSUB CreateTransaction
32. Create Rate change records in TrnMain for DRArrears (Set the Link record the same as first Tran)
33. Call the generic Transaction creation routine
34. Create Rate change records in TrnMain for CRArrears
35. Call the generic Transaction creation routine (Set the Link record the same as first Tran)
36. delete any schedules
37. only process this section if there are open instalments
38. Get all the Adjustments, and change their Interest rate fields
39. Change the Interest Rates on Every Adjustment
40. Read the Adjustment record
41. Calculate the Adjustment Rates
42. Call - BchCalcNewAdjustInterestRates(adjId,newLoanEffRate,newDealRates,err)
	1. Calculates a new Effective rate. Accepts ifchangerates.
	2. Read the Deal record
	3. Calculate the Loan Effective Rate
	4. Get the correct rate from ifchangedrates, with the correct currency
	5. Check the New Loan rate against the product ceiling and floor rates
	6. Check the New Loan rate against the Usury file
	7. Calculate the Total Effective Rate for this Deal
43. Update the Adjustment Interest Rate Fields
44. Update the Adjustment Differential Fields
45. Update the Statutory values
46. Update the Adjustments Loan, Arrears and Credit Effective Rates (Total Eff Rates)
47. Check if we need to recalculate the Instalment Schedules (If more than one open period exists)
48. Call - ChkAmtOfOpenPeriods(dealId,openCnt)
	1. Returns the number of open periods in the principle schedule of a deal (All records with a status of NULL in field 28 in TrnInstalment)
	2. Get the Principle schedule
	3. Bscan the instalment records
	4. Get file Name
	5. Loop and check number of open periods
	6. Read the record
49. Recalculate all the Schedules for this deal
50. Loop and recalculate each schedule seperately
51. Moved initialisation to here to add all the instalment amounts together
52. Pack the Schedule into ifinstalmentset format for recalculation
53. Ignore short term schedules that have already expired
54. Insert a Rate Change Event into the Events Table
56. If this is a tax schedule, use the tax interest rate
57. Recalculate the New ifinstalmentset
58. Populate the Events table from the ifinstalmentset variable
59. Check if the effective date is on the loan start date
60. Check for other rate changes
61. Change value of existing rate change event
62. Insert the interest rate event right after the opening balanced
63. Check for other rate changes
64. Change value of existing rate change event
*--------------------- Additional code to cater for Periodic Charges --------------------
65. clear periodic charges
66. Get the charge information from MstCharges
67. Locate for the Currency to be able to determine the finance (spread, once off, etc)
68. If the charge is Reducing Balance inculsive
69. If the charge is Reducing Balance Exclusive
70. Changes BT 907
71. Get the Original Interest rate from opening balance record
72. Close all rate change events
73. recalculate the instalment amount
74. Changed to recognise pinned instalments
75. Unpack the schedule into TrnInstalment
76. Call - TrnInstalmentsetUnPack(schedId,err)
	*--- This routine selects all TrnInstalment transactions for a certain deal
	*    and Deletes them from TrnInstalment. It then reads the Multi-Valued
	*    TrnSchedule record, and re-creates the TrnInstalment Transactions from it
	*    2010-06-25 - code reverted back to previous version because of write failures
	1
77. Calculate the UFC changes and post to TrnMain
78. Get the original Ufc
79. Set new UFC Amount
80. Calculate the differance to post to the Ledger
81. Call the generic Transaction Creation routine
*--------- Added code here for secondary rental rate changes NAS 2005-09-27
82. Process secondary rental rate changes
83. Status on TrnSecRental Record is only modified by Acquire - Client has no access
    Statuses can only be 'PENDING''RELOADED''ACTIVE''SETTLED''EXPIRED''CANCELLED'
84. Do we have a Term to validate against - ie 'ACTIVE' and not Indefinate
85.Must be Indefinate term ( no expirydate to check against
   Just fall throu with ValidSECREN = @TRUE
86. Write away updated record
87. update pending record for secondary rental if it exists
88. Lets write the deal away
89. update pending record for deal if it exists
90. Create/Update rate change letter for this actor
91. there were open instalments so produce a letter
92. Create a TrnBatchLetter record
93. Set the record id
94. Read the record
95. Customer address
96. call -  AnyActorAddr(custAddr,actorId,'PO','Y','Y')
	*    get an actor's address from AddrType specified
	*    AddrType : eg PO
	*    DefInd : set to something to default prefered address
	*             if address not found, otherwise null is returned
	*    IndInd : indicator to include postal code
	*           : set it to something to be on
	*
97. Previous Interest rate
98. populate old interest rate data
99. populate new interest rate data
100. Write away the TrnRateChangeLetter record
