# Payum PostFinance Flex
Payum Gateway For [PostFinance Checkout](https://checkout.postfinance.ch)

## Requirements
- PHP 8.0+
- [Payum](https://github.com/Payum/Payum)

## Information
This extension currently **does not** support multiple line items. 
It only creates one line item which contains all the total information of the given order.

***

## BackOffice

### Environments
Use multiple spaces to determine test/production.

### Webhook
You need to define a global webhook: `https://your-domain.com/payment/notify/unsafe/[YOUR_POSTFINANCE_FLEX_GATEWAY_NAME]`

***

## Changelog
See [CHANGELOG.md](CHANGELOG.md).

## Copyright and License
Copyright: [DACHCOM.DIGITAL](https://www.dachcom-digital.ch)
For licensing details please visit [LICENSE.md](LICENSE.md)
