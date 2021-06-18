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
>  if rateType = "Eo" && newRate > prevRate THEN rateType = "Va"
>  if rateType = "Eo" && newRate < prevRate THEN rateType = "Fi"
>  if rateType = "Do" && newRate > prevRate THEN rateType = "Fa"
>  if rateType = "Do" && newRate < prevRate THEN rateType = "Va"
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




