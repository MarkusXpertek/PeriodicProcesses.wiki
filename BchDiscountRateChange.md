# BchDiscountRateChange
* Global rate change routine for TrnDiscount deals
* Routine to change the Interest rates accordingly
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
       - // InterestRateDetail wit latest and valid active date
    3. populate the common block numerator and denominator values
    4. get the relevant schedule number
    5.  CALL TrnDiscInstalmentsetPack(scheduleNo,err)
        * Locates all Records for a deal in TrnInstalment and translates them
        * into Multi-Valued records in TrnSchedule with dealId:schedNum as the Key
        1. Select all TrnInstalment records to build up Multi Value TrnSchedule record
        2. Loop and Build a TrnSchedule Record for Each Schedule
        3. Read the instalment record and append to Work record
        4. Locate and Insert the Transactions into Work record
        5. Make sure there is open periods in the schedule, else set to null
    6. CALL PopulateScheduleEvents
        * Populates the 'ifevents' common block variable
        * from an Existing instalmentset
        1. Get the loan Start date (same as Opening balance date)
        2. Get the loan End date (Last instalment is loan End Date)
        3. Create a Schedule event table
        4. Insert the events from the existing schedule
        5. Locate the correct date, and insert transaction
        6. Force adjustment indicator on to prevent recalculation of closed events
           But don't mess with pinned instalments\
        7. This is to prevent the removal of closed structured payments when re-calculating
           Check for Closed periods first
        8. Build the specific transaction
        9. Build the new instalmentSet variable, with the Closed period trans
        10. If it was a instalment
        11. Bullet payment must overwrite any normal payment on same date
        12. With a instalment, there may be a manual payment as well
        13. An instalment may be a fixed payment
        14. An instalment may be an interest only payment
        15. An instalment may be a zero payment
        16. An instalment may be a residual payment
        17. There is a normal instalment. Overwrite it
        18. Insert the Closed event, if it is a closed event
        19. If it was capitalization
        20. Insert the Closed event, if it is a closed event
        21. If it was a Ad-Hoc Transaction
        22. Changed here to consolidate multiple ad-hoc transactions on same day
        23. If this Ad-hoc is closed, insert it as closed
        24. If it was an escalation
        25. If this escalation is closed, insert it as closed
        26. If it was a Rate change
            If this Rate change is closed, insert it as closed
        27. Residual value type "V"
            If this event is closed, insert it as closed
        28. Special conversion type "X"
            If this event is closed, insert it as closed
        29. If an adjustment event was added then save it in a variable
        30.  Set the instalmentset Common block var, to the new instalmentset
    7. determine the date in the events table and insert or adjust the events as needed
    8. Check if the effective date is on the loan start date
    9. Check for other rate changes
    10. Change value of existing rate change
    11. Insert the interest rate event right after the opening balance
    12. Check for other rate changes
    13. Change value of existing rate change
    14. Changes for discounts having later start date
    15. run the relevant calculation routine
    16. GOSUB DoCalc
        
    17. Close all rate change events
    18. recalculate the instalment amount
        









