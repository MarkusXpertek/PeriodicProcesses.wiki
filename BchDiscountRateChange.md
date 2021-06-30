# BchDiscountRateChange
* Global rate change routine for TrnDiscount deals
* Routine to change the Interest rates accordingly
* Include common block variables
1. Populate ifchangedrates matrix with rate changes
2. CALL CreateRateChangeMatrix(matrixType,procFile,err)
    * Populate changedratematrix with changed rates (RateID and rate %)
    * from MstInterestRate where the old effevtive date is less than or
    * equal to system run date and the Process date on MstInterestRate is
    * equal to the system run date
    * Include common block variables
    1. Select all the rates from the MstInterestRate file
    2. Loop for each rate record
    3. Determine the Latest Old Effective date
    - if not a NCD rate
      - Check if the Process Date of this record is Today, and that OldEffectiveDate is before today or today
      - set applied to true
      - Populate the Rate Change Matrix
    - if NCD rate
      - Determine the Latest Interest rate
      - Populate the Rate Change Matrix
3. Check if ifchangedrates is populated with data or if no rate change is necessary
4. get the interest rate records that should be applied on this current system date
5. Select the Valid (Deals not Settled - with Generate Transaction Indicator set to YES) DiscountDeals to process (by dealcode) from TrnDiscount an has a interest rate that changed and is saved in the RateChangeMatrix
6. Loop for every deal, and change the rates, schedules, arrears, and adjustments for the deal
7. Set the deal id
8. Set the Actor Id
9. This rate change is in the future (or today)
10. Read the product record for GlbCreateTransaction
11. BeginTransaction
    1. get the new rate applicable from the current system date 
    2. GOSUB DoRates
       - Get the correct/latest rate from ifchangedrates, with the correct currency 

    3. 


