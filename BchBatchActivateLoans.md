# BchBatchActivateLoans
- Activate loans with a Status of Batch Activate
- Added functionality for capped and collared rates
- Added functionality for Reloads

1. Select all the Deals with a BatchActivate Status or BATCHRELOAD Status, Valid Structure and DealStartDate > thisRunDate
2. check if deal is pressent int the Pending table, if yes go to next deal
3. Identify Original dealId if this is a reloaded deal
# Begin Transaction
6. Get dealType to deturmine if Rental or not
7. Get the Actor info of the deals customer
8. Get the related product info
9. Update PendingUtilization field on the related facility
- PendingUtilization = PendingUtilization - deal's total principle value      * Just make sure this is correct
# GET LATEST INTEREST RATES AND RECALC SCHEDS
10.  Check if BaseInterestRate is NCD
- if NCD update ExpiryDate by adding interest-NCDPeriod to thisRundate
11. Check NCD's for arrearsInterest
- if NCD update ExpiryDate by adding interest-NCDPeriod to thisRundate
12. Check NCD's on Credit Interest rate
- if NCD update ExpiryDate by adding interest-NCDPeriod to thisRundate
13. Check NCD's for tax interestRate
- if NCD update ExpiryDate by adding interest-NCDPeriod to thisRundate
14. CALL BchCalcAllInterestRates(dealId,newLoanEffRate,newArrEffRate,newCrEffRate,newTaxEffRate,newDealRates,newArrRates,newCrRates,newTaxRates,loanRates,drRates,crRates,err)
> - Calculates all new Effective rates. Populates matrices of rate changes to be processed
> - Used by BchBatchActivate Loans to handle capped and collared rates
> # LOAN EFFECTIVE RATE
> 1. set LoanRateCode to Deal InterestBaseCode
> 2. set loanCurrency to Currency of related product
> 3. set prevMargin to deal interest differential
> 4. set prevRAte to loanEffectiveInterestRate
> 5. set newMargin to prevMargin
> 6. Get all the valid rate changes from relevant interestRate, with the correct currency  
> - Validb Rate- correct currency, newEffectiveDaste is less or equal to deal StartDate and interest Applied field is true
> 7. Check if rate has been processed by checking if Applied indicator is true
> 8. set RateType to deal's fixedOrVariableInd
> 9. Calculate the new effective rate using the original margin
> - newRate = InterestRate Percentage + prevMargin/deal interest differential
> 10. Calculate the variation from the original margin (to be used when changing from 'Fi' to 'Va')

> -  if rateType = "Eo" && newRate > prevRate THEN rateType = "Va" 
> -  if rateType = "Eo" && newRate < prevRate THEN rateType = "Fi"
> -  if rateType = "Do" && newRate > prevRate THEN rateType = "Fa"
> -  if rateType = "Do" && newRate < prevRate THEN rateType = "Va"

> 11. Apply the changes to the variables
> - if rateType is "Va"/Variable
> > - set newDealRatesCalc to Interest's Percentage
> > - set newDealRates<1>/(dealInterestRate) to Interest's Percentage + interestDiffirential + (marDiff = prevMargin -  Interest's Percentage)
> > - set newDealRates<2>/(interestDiffirential) = newDealRates<2>/(interestDiffirential) + marDiff
> > - set newDealRates<3>/((loanStatutoryDifferential) = 0
> If the effective rate changed then update the prevailing rate
>
> prevRate = newRate
>
> - if rateType is "Fi"/Fixed
> > - Change the differantial on this deal, and not the loan effective rate
> > - set newDealRatesCalc to Interest's Percentage 
> > - newMargin = newDealRates<1>/(dealInterestRate) - NewLoanRate/(Interest's Percentage)
> > - newDealRates<1,loanRateLoop> = NewLoanRate/(Interest's Percentage) + newMargin
> > - newDealRates<2,loanRateLoop> = newMargin
> > - newDealRates<3,loanRateLoop> = 0
> 12. Populate rate change array
> > LOCATE(intRateRec<15,tmpLoop>:":":LoanRateCode<1,loanRateLoop>,dealRates,1;rpos;"AL") ELSE
> > -     dealRates = INSERT(dealRates,1,rpos;intRateRec<15,tmpLoop>:":":LoanRateCode<1,loanRateLoop>)
> > -     dealRates = INSERT(dealRates,2,rpos;newDealRates<2,loanRateLoop>)
> > -     dealRates = INSERT(dealRates,3,rpos;NewLoanRate)
> > **** need some clarity
> 13. Calculate the Total Effective rate at each rate change
> - Copy of GlbEffCalc used for backdated deals (only sees interest rate records theat have the processed flag set)
> >  CALL GlbEffBackCalc(intValue,prodCurr,valueType,intType,intBaseCode,intDiff,effRate,totEffRate,dealRec<35>,dealRec<35>)
> > - check what type of interest
> > - Case intType ="B"
> > - - Empty Diff rate for blank base rate code
> > - - check diff for blanks and change to 0
> > - - Do Effective rate calc
> > - - set up mv for values
> > - - sort the values
> > - - Change values to persentage
> > - - Calculate total effective interestRate
> > - - Convert amount to internal
> > - For Tiered types
> > - CASE intType = 'T'
> > - - Empty Diff rate for blank base rate code
> > - - check diff for blanks and change to 0
> > - - Do Effective rate calc
> > - - set up mv for values
> > - - get current eff rate from value table
> > - For normal type only one entry allowed and calculated
> > - CASE intType = 'N'
> > - - Empty Diff rate for blank base rate code
> > - - check diff for blanks and change to 0
> > - - Do Effective rate calc
> > -  Default case for no interest type
> > - CASE 1
> 14. Calculate the current Total Effective Rate for this Deal
> 15. if the new effective rate is negative then set it to zero
> # ARREAR EFFECTIVE RATE 
> # CREDIT EFFECTIVE RATE 
> # TAX RATE 

15. Retain the original quoted rates
- OriginalLoanRate = deal.dealInterestRate
- origDrRate = deal.ArrearsInterestRates
- origCrRate = deal.CrInterestRates
16. Update the Deal(Loan, Arrears, Credit, Tax) Interest Rate Fields
- set Loan Interest Rate to newDealRates<1> *calculated in BchCalcAllInterestRates
- set Arrears Interest Rate to newArrRates<1> *calculated in BchCalcAllInterestRates
- set Credit Interest Rate to newCrRates<1> *calculated in BchCalcAllInterestRates
- set Tax Interest Rate to newTaxRates<1> *calculated in BchCalcAllInterestRates
17. Update the Loan differential fields 
- set dealInterestDiff to newDealRates<2> *calculated in BchCalcAllInterestRates
18. Update the Arrears differential fields
- set DrArrearsInterestRate to newArrRates<2> *calculated in BchCalcAllInterestRates
19. Update the Credit differential fields
- set CrArrearsInterestRate to newArrRates<2> *calculated in BchCalcAllInterestRates
21. Update the Statutory fields
-  set StatutoryDiff to newDealRates<3> *calculated in BchCalcAllInterestRates
22. Update the NCD Expiry dates
- LoanNCDExpiry to newDealRates<4>
- ArrearsNCDExpiry to newArrRates<4>
- CreditNcdRates to newCrRates<4>
- TaxNCDExpiry to newTaxRates<4>
23. Total Effective rates
- 
24. Added checks to ensure that the deal rates agree with the rate changes to be posted
25. Recalculate all the Schedules for this deal
26. Loop and recalculate each schedule seperately
27. Pack the Schedule into ifinstalmentset format for recalculation
28. Get the charge information from MstCharges
29. Locate for the Currency to be able to determine the finance (spread, once off, etc)
30.If the charge is Reducing Balance inculsive
31. If the charge is Reducing Balance Exclusive
32. If this is a tax schedule, use the tax interest rate
33. Changed to use existing rate in schedule as part of BackDated Rates development
34. Get the initial rate from the schedule
35. Populate the Events table from the ifinstalmentset variable
36. CALL PopulateScheduleEvents 
>
37. Tax is financed at different rate
38. Spread charge is financed at zero rate
39. Locate correct currency setting in charge record
40. set commission perc
41. Changed for new commission structures
42. Removed call to recalculate schedules for backdated rates
43. recalculate the instalment amount
44. Unpack the schedule into TrnInstalment
- Create Rate change records in TrnMain for Loan Interest Rate Change
- Changed here to add all rate changes for backdated deals
- Changed for capped and collared rates
45. Process initial rate setting
46. Process subsequent rate changes
47. Call the generic Transaction creation routine
48. GOSUB CreateTransaction
- Create Rate change records in TrnMain for DRArrears (Set the Link record the same as first Tran)
- Changed here to add all rate changes for backdated deals
- Changed for capped and collared rates
49. Process initial rate setting
50. Process subsequent rate changes
51. Call the generic Transaction creation routine
52. GOSUB CreateTransaction
- Create Rate change records in TrnMain for CRArrears
- Changed here to add all rate changes for backdated deals
- Changed for capped and collared rates
53. Process initial rate setting
54. Process subsequent rate changes
56. Call the generic Transaction creation routine
57. GOSUB CreateTransaction

58. If interem loan, do not process instalment records
59. Get the Ufc Balance by summing all interest amounts in all schedules (Type = 'C')
60. Loop for all the Schedule Transactions
61. Check if this is an Extra's financed schedule
62. If opening Balance
63. If it is a Capitalsation Transaction
64. Loop through the Taxable Extras Tax Amount
65. Sum the Taxable extra's amounts
66. Get the capital
67. Get the Tax amount
68. If the Tax is Exclusive, add it to the Capital Amount, before posting Transaction
69. Exclude tax for Rental type deals
70. Create the Deal Actioning Transactions in TrnMain (Set the Link record the same as first Tran)
71. Call the generic Transaction creation routine
72. GOSUB CreateTransaction
73. if there are any internal postings to do then 
74. Get the tax code associated with the deal
75. Read the Tax Record
76. if there is a factor adjustment
77. Call the generic Transaction creation routine
78. GOSUB CreateTransaction
79. If there is a deposit
80. Check if deal type has Tax On Deposit
81. Read the Tax Record
82. Call the generic Transaction creation routine
83. GOSUB CreateTransaction
84. Get next trnTranRef sequential counter
85. Lets create the TrnTranRef Record
86. Create Transactions for all Charge records
87. Loop for all charges
88. Read the Charge record, to determine the Transaction type to use
89. Determine if the Charge is Once-Off
90. Read the Tax Record
91. If the Charge is a percentage
92. Calculate the Tax portion
93. Create the Transaction, but not if it is a periodic charge
94. If the asset depreciation indicator set to Yes then set some dates
95. Get the Associated Assets
96. Only depreciate if there is a asset for this deal
97. calculate asset split percentages 
98. Don't recalculate if assets have been transferred
99. Call the generic Transaction creation routine
100. GOSUB CreateTransaction
101. Check for Early Payout records
102. If this is not a reload and no payout record has been created....
103. Create a TrnPayment Record for the Supplier of Each asset associated with the Deal
104. If the BrokerCode is not empty, and MstBrokerType has payment Type of Upfront, Create TrnCommision record in TrnMain
105. Get the Facility code from the Deal
106. Read the Facility Record
107. Get the Broker type from MstActor
108. Locate the Facility Category in the Actor, to determine Broker Type
109. If there is no Broker Type, but a Broker, then there is a problem. Stop routine
110. Write TrnCommission
111. Calculate Commission
112. Changed for new commission structures
113. Calculate commission percentage (field 135 will only contain a value if the user or Reward has populated it)
114. Calculate the tax on commission
115. Read the Tax Record from the structure record
116. Set Fields
117. set parms to calculate next day
118. Write commission Record
119. Determine if the Broker type is Upfront
120. Create the Commission entry in TrnMain
121. Call the generic Transaction creation routine
122. GOSUB CreateTransaction
123. Pay the Broker the Commission (Create TrnPayment record)
 CreatePaymentCommisionOnLine has been changed to accept an amount parameter
 Check for Early Payout records.....
124. If this is not a reload and no payout record has been created....
125. Locate the first (Opening Balance) records in TrnInstalment and set their Status to Closed
126. There is a porblem reading the Instalment Records
127. Changed to prevent the Next Invoice Date from being updated - now handled by BchRaiseInvoices If the StatementInvoice indicator is set to 'I' and ConsolidatedInvoiceIndicator to No
128. Calculate the Next Invoice Date
129. Populate the NextInvoiceDate with the Calucated date
130. If ConsolidatedInvoiceIndicator is set to Yes then check NextInvoiceDate from MstActor file
131. If the Next InvoiceDate from MstActor is Empty or less than ThisRunDate
132. Calculate the New date
133. Populate the NextInvoiceDate with the Calucated date
134. Update the NextInvoiceDate field on the Actor file
135. The NextInvoiceDate in MstActor file contains a valid date... Populate the TrnDeal's field too
136. End of changes to Next Instalment Date
137. If the StatementInvoice indicator is set to "N"
138. Calculate the Next Statement Date
139. Populate the NextInvoiceDate with the Calucated date
140. Change the TrnDeal Status to Active
141. Set usury last update date
142. Set Accrual, and Arrears Balance
143. Set Next IC date
144. Insert Arrears Balance
145. Loan Accrual, Arrears Accrual Balances
146. Change the StatusChangeDate to the Current system run date (ifthisrundate)
147. Get Facility
148. SYSDATA assigned value of dealRec
149. sysdata may have changed, therefore update the deal
150. If this is a reloaded deal then reverse all transactions on the old deal and change the statuses





