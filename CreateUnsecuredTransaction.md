*--- This is a subroutine to create transactions in TrnMain
*--- Include transaction common block

*--- Added to resolve problems on some installations


*--- Initiate flags


* some clients want facilities updating with system DE tran like CAP, ACAP, INS etc
* FORCEFACILITYUPDATE parameter will deal with those clients
* and also prevent the 649 errors in day end


*--- assign the reference number type

*--- Initiate posting total to zero
*--- Initialise link
*--- get the transaction currency and compare it to the deal currency
*--- set indicator to do currency conversion
*--- Initialise RETURN flag and message
*--- if the period is not set then set it here
*--- Get the deal month for TrnMain File allocation
*--- Retrieve the transaction type from the common block
*--- If the transaction type is for rate change then do an interest rate posting
*------ If the transaction type is not set, then set the abort flag
*--------- If the transaction type is set then read the transaction type record from file else set the abort flag
*------ Check if the transaction type abort flag has been set
*--------- If the flag has been set then abort transaction creation
*------ assign the charges applicable on the trantype record
*------ Count the amount of postings set in the transaction type
*------ Loop through the postings
*--------- Initialize variables
*--------- Retrieve the source of accounts
*--------- If the source is product account
*------------ get the product account number position
*------------ otherwise default to the suspense account
*------------ if the suspense account number is also not found then return an error
*--------- If the source is actual account
*--------- If the source is charge account
*--------------- Locate the deal's currency in the charge
*------------ Find the charge with the transaction type same as this transaction type
*--------------- Locate the deal's currency in the charge
*------------------ If the deal's currency could not be found in the charge's record, then create no transactions for the charge
*--------------- If the charge record could not be read then no transaction records should be created
*--------- Check the type of the system account indicator
*------------ If the system account indicator is "Common Block" then loop through each posting in the common block
*--------------- Set the static transaction fields
*--------------- Determine how many postings are set in the common block
*--------------- Loop through each common block posting and create the transaction
*------------------ Initiate the dynamic transaction fields
*------------------ Set the dynamic transaction fields
*------------------ avoid doing postings for zero amounts or null amounts
*------------------ Get the next transaction key only if processing can go further than this point
*------------------ If it is the first posting transaction being created then set the transaction link to this transaction key
*------------------ Do the currency convertion on the amount
*------------------ the narrative is empty then use the default narrative
*------------------ Set the fields in the transaction record to be populated
*------------------ Add the amount to the posting total
*------------------ Write the new transaction away to file
*--------------- set the postings validation variable to zero since postings may be one legged
*------------ if the source is product or actual then
*--------------- Retrieve the transaction type
*--------------- Retrieve the GL account number from the transaction type record
*--------------- Retrieve the deal reference
*--------------- Retrieve the structure code
*--------------- Check what amount to use from the transaction type record
*--------------- Check to see if transaction has both capital and tax
*--------------------- Retrieve the capital amount
*--------------------- Retrieve the interest amount
*--------------------- Retrieve the charge amount
*--------------------- Retrieve the tax amount
*--------------------- Retrieve the finance charges
*--------------------- Retrieve the commission
*--------------------- Retrieve the total amount
*--------------- avoid doing postings for zero amounts or null amounts
*--------------- Get the next transaction key only if processing can go further than this point
*--------------- If it is the first posting transaction being created then set the transaction link to this transaction key
*------------------ Check if charge transaction on a transaction type are being posted
*--------------------- If charge transactions on a transaction type are being posted then the same link should be used as the original transaction type postings
*--------------- own link for tax
*--------------- if the amount came in as negative then switch it to positive to allow for valid postings
*--------------- Read record for locking
*--------------------- Make the amount a debit (positive)
*--------------------- Make the amount a credit (negative)
*------------------ Set the Customer Account Type accordingly
*--------------- Retrieve the reference number
*--------------- Retrieve the default narrative
*--------------- Retrieve the post date
*--------------- Retrieve the effective date
*--------------- Retrieve the period
*--------------- Retrieve the status
*--------------- Populate the transaction record
*------------------ start by getting the deal ready for updating
*------------------ do the currency conversion
*------------------ then update the deal record
*------------------ if any currency conversions were done that's all there is to do
*------------------ If the currencies are the same - check for use of a different Nostro account (receipting from multiple bank accounts)
*--------------------- Check that this posting was to a Nostro account and re-route it if necessary
*--------------- Add the amount to the posting total
*--------------- determine what balance on the deal record is to be updated based on the "entryType" value
*--------------- update the deal record
*------------------ now that all processing is done, update the deal record
*--------------- check if the facility record has to be updated and process accordingly
*--------------- Write the record away
*--------------- Set idxlink back for non tax and capital trans
*------ Check if the posting total is zero(Except for the one legged transaction types)
*------ Process the charges on the transaction type
*------ Loop through all the charges and find the ones that have the same currency as the deal
*--------- Read the charge record from file
*--------- Retrieve the transaction type for the charge
*--------- Retrieve the narrative for the transaction type
*--------- Determine the charge amount
*----------- If the charge's value type is amount
*----------- If the charge's value type is percentage
*----------- Retrieve the capital balance of the deal
*----------- Determine the charge as a percentage of the deal's capital balance
*--------- Check that the charge amount falls within the minimum and maximum amounts of the charge
*--------- Determine the tax that is associated with the charge
*------------ Read the tax type on the charge
*------------ Read the tax record from file
*------------ Determine the tax amount on the charge
*--------- Clear all the common block variables that changes for every call to GlbCreateUnsecuredTransaction
*--------- Set the necesarry common block variables
*--------- Set the common block variable that indicates that charge transactions on a transaction type are going to be created
*--------- Call the GlbCreateUnsecuredTransaction routine to create the charges' transactions
*--------------- Clear the common block variable that indicates that charge transactions on a transaction type are going to be created
*--------- Clear the common block variable that indicates that charge transactions on a transaction type are going to be created
*--- Check if the deal record needs to be cleared before returning to calling routine