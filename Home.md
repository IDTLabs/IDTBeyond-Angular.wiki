#Home

In order for you to use this sample application, you first need to create an account in our [IDT Beyond Portal](https://portal.idtbeyond.com) and accept the terms of service. Once you verify your email address, and then log in, you will see a Sandbox application already created for you.


=====

###Country

Select the country where the phone number originates.

###Carrier

Select the carrier providing service to the phone number.

###Topup Amount

Select the amount that you would like to topup the phone with, from the list. **NOTE:** if the product amount is an open-range product, a manual entry field will open up to accept input. Topup amounts are in US currency.

###Local Value Lookup

After selecting a product topup amount, you have the option of doing a local value lookup. _Currently, this is not available on open-range products._

###Phone Number

Enter the phone number to topup. For the sake of this demonstration application, we use the best practice of requiring validation, prior to submission. Our API runs number validation as a flight-check on each transaction anyway, but we feel that this should be handled locally, and provide a method to do so. 

> If you would like to use a great local library for this function, try [Google's](https://github.com/googlei18n/libphonenumber).

###Prepare Topup


