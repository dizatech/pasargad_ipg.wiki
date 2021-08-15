## Payment Cycle
For a payment transaction we have to request a payment via web service. If our request is successful the IPG will return a token which we should use while redirecting customer to payment page. Customer will be redirected back to our desired URL(redirect address) from payment page via a GET request carrying data which may be used to check and verify customer's transaction using web service.
## Request payment
For a payment transaction we should send a payment a request to IPG and acquire a token. This may be accomplished by calling `getToken` method.
### Instantiating an IPG object
for instantiating an IPG object we should call `Dizatech\PasargadIpg\PasargadIpg` constructor passing it an array of required arguments containing:
* merchant_code: your payment gateway merchant code
* terminal_code: your payment gateway terminal code
* private_key: your payment gateway private key XML string
#### Code sample:
```php
$args = [
    'merchant_code' => '123',
    'terminal_code' => '456',
    'private_key'   => '<RSAKeyValue></RSAKeyValue>'
]; //Replace arguments with your gateway actual values 
$ipg = new Dizatech\PasargadIpg\PasargadIpg($args);
```
### `getToken` method
#### Arguments:
* amount: payment amount in Rials
* invoice_number: unique invoice number(can contain letters)
* invoice_date: invoice date in `Y/m/d H:i:s` format
* redirect_address: URL to which customer may be redirected after payment
#### Returns:
An object with the following properties:
* status: `success` or `error`
* token: in case of a successful request contains the generated token which may be used while redirecting customer to payment page
* message: contains error message when `status` is `error`
## Redirecting customer to payment page
If `status` property of the result of calling `getToken` is `success` we can redirect customer to payment page URL which is currently `https://pep.shaparak.ir/payment.aspx`. The acquired token should be appended to the end of this URL to form something like `https://pep.shaparak.ir/payment.aspx?n=123`. Please note that 123 should be replaced with the acquired token.

#### Code sample:
```php
$args = [
    'merchant_code' => '123',
    'terminal_code' => '456',
    'private_key'   => '<RSAKeyValue></RSAKeyValue>'
]; //Replace arguments with your gateway actual values 
$amount = 10000; //Replace it with actual amount in Rials
$invoice_number = 1; //Replace it with unique order id
$invoice_date = '2021/01/16 11:55:20'; //Replace it with actual invoice date
$redirect_address = 'http://my.com/verify'; //Replace with your desired callback page URL
$ipg = new Dizatech\PasargadIpg\PasargadIpg($args);
$result = $ipg->getToken( $amount, $invoice_number, $invoice_date, $redirect_address );
if( $result->status == 'success' ){
    header( 'Location: https://pep.shaparak.ir/payment.aspx?n=' . $result->token );
    die();
}
else{
    echo "Error: {$result->message}";
}
```
## Payment check and verification
After payment the customer will be redirected back to the redirect address provided in payment request phase via a GET request carrying all necessary data. Data fields sent by IPG are:
* tref: Payment reference id which may be saved for further use and displayed to customer
* iN: Unique invoice number used in payment request phase to acquire payment token
* iD: invoice date

Using the mentioned parameters we should check payment status via `checkTransaction` method.
### `checkTransaction` method
#### Arguments:
* invoice_number: unique invoice number
* invoice_date: invoice date in `Y/m/d H:i:s` format
#### Returns:
An object with the following properties:
* status: `success` or `error`
* amount: in case of a successful request contains the actual amount paid by customer which should be compared to the invoice amount
* message: contains error message when `status` is `error`
#### Code sample:
```php
$args = [
    'merchant_code' => '123',
    'terminal_code' => '456',
    'private_key'   => '<RSAKeyValue></RSAKeyValue>'
]; //Replace arguments with your gateway actual values 
$invoice_number = $_GET['iN'];
$invoice_date = $_GET['iD'];
$ipg = new Dizatech\PasargadIpg\PasargadIpg($args);
$result = $ipg->checkTransaction( $invoice_number, $invoice_date );
```
If we get `success` status we have to continue and verify the transaction via `verifyTransaction` method.
### `verifyTransaction` method
#### Arguments:
* amount: payment amount
* invoice_number: invoice number (value sent by IPG via GET can be used)
* invoice_date: invoice date (value sent by IPG via GET can be used)
#### Returns:
An object with the following properties:
* status: `success` or `error`
* message: contains error message when `status` is `error`

#### Code sample:
```php
$args = [
    'merchant_code' => '123',
    'terminal_code' => '456',
    'private_key'   => '<RSAKeyValue></RSAKeyValue>'
]; //Replace arguments with your gateway actual values 
$invoice_number = $_GET['iN'];
$invoice_date = $_GET['iD'];
$amount = 10000; //Replace it with actual amount in Rials
$ipg = new Dizatech\PasargadIpg\PasargadIpg($args);
$result = $ipg->verifyTransaction( $amount, $invoice_number, $invoice_date );
```
## Reversing Transactions
In case we need to cancel customer order immediately after payment (maximum 2 hours later) we can simply reverse the payment transaction which may result to full and instant refund to customers bank account. For reversing transactions we can call `refundPayment` method.
### `refundPayment` method
#### Arguments:
* invoice_number: unique invoice number
* invoice_date: invoice date in `Y/m/d H:i:s` format
#### Returns:
An object with the following properties:
* status: `success` or `error`
* message: contains error message when `status` is `error`
* shaparak_ref: Shaparak Reference ID when `status` is `success`
#### Code sample:
```php
$args = [
    'merchant_code' => '123',
    'terminal_code' => '456',
    'private_key'   => '<RSAKeyValue></RSAKeyValue>'
]; //Replace arguments with your gateway actual values 
$invoice_number = 1;
$invoice_date = '2021/01/16 12:23:14';
$ipg = new Dizatech\PasargadIpg\PasargadIpg($args);
$result = $ipg->verifyTransaction( $amount, $invoice_number, $invoice_date );
```