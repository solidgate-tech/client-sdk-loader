**1.46.0**

Added **loading context** reporting:
- The SDK object resolved by **SdkLoader.load** now carries a hidden read-only **__loadingContext__** marker (`sdk-loader`), which the payment form reports on init so integrations through the loader can be told apart from plain script-tag ones

**1.45.0**

Fixed the **ZipCode** value of the **AdditionalFieldName** enum: it was spelled with a Cyrillic "C" (U+0421) instead of the Latin one and is now `zipCode`, matching the name the payment form sends in **InteractionMessage** events and the **zipCodeLabel** / **zipCodePlaceholder** keys of **formParams**

**1.44.0**

Added **BLIK Recurring** payment method support:
- Added **BlikRecurring** to the **PayableEntity** enum
- Added **blik-recurring** to the **entity** field of **MountedMessage** event
- Added **blik-recurring** to the **name** field of **InteractionMessage** event

**1.43.0**

Added **resetEnabled** for the **Bizum** and **MB Way** buttons:
- Added **resetEnabled** to **bizumButtonParams** in the **InitConfig** interface
- Added **resetEnabled** to **mbwayButtonParams** in the **InitConfig** interface

**1.42.0**

Added **Satispay** payment method support:
- Added **Satispay** to the **PayableEntity** enum
- Added **satispay** to the **entity** field of **MountedMessage** event
- Added **satispay** to the **name** field of **InteractionMessage** event
- Added **satispayButtonParams** (containerId, enabled, height, theme) to the **InitConfig** interface

**1.41.0**

Added **GCash** payment method support:
- Added **GCash** to the **PayableEntity** enum
- Added **gcash** to the **entity** field of **MountedMessage** event
- Added **gcash** to the **name** field of **InteractionMessage** event
- Added **gcashButtonParams** (containerId, enabled, height, resetEnabled) to the **InitConfig** interface

**1.40.0**

Added **Klarna Network** payment method support:
- Added **KlarnaNetwork** to the **PayableEntity** enum
- Added **klarna-network** to the **entity** field of **MountedMessage** event
- Added **klarna-network** to the **name** field of **InteractionMessage** event
- Added **klarnaNetworkButtonParams** (containerId, enabled, theme, shape, intents, height) to the **InitConfig** interface

**1.39.0**

Added **processing** event:
- Added **Processing** to the **MessageType** enum and **processing** to the **SdkMessage** map
- Added the **ProcessingMessage** event type with the **order** (OrderShort) and **entity** (PayableEntity) payload, emitted once per payment when the order first enters the processing status

**1.38.0**

Added **last4** to the **card** event:
- Added **last4** (last four digits of the PAN) to the **card** payload of the **CardMessage** event type

**1.37.0**

Added **dark theme** support for the **MB Way** button:
- Added **theme** (`light` | `dark`, defaults to `light`) to **mbwayButtonParams** in the **InitConfig** interface

**1.36.0**

Added **invoicePreview** event and **updateCheckout** method support:
- Added **InvoicePreview** to the **MessageType** enum and **invoicePreview** to the **SdkMessage** map
- Added the **InvoicePreviewMessage** event type with the **invoicePreview** payload
- Added **CheckoutInvoicePreview**, **CheckoutInvoicePreviewAmounts**, **CheckoutInvoicePreviewTax**, **CheckoutInvoicePreviewLineItem** types
- Added the **updateCheckout** method to the **ClientSdkInstance** interface
- Added **UpdateCheckoutConfig**, **UpdateCheckoutLineItem**, **UpdateCheckoutDiscount**, **UpdateCheckoutSubscriptionData**, **UpdateCheckoutTrial**, **UpdateCheckoutTrialPeriod**, **UpdateCheckoutResult** types

**1.35.0**

Added **walletCardType** event support:
- Added the **walletCardType** subscription overload (subscriber + **pauseUntil**) to **ClientSdkInstance.on** and **ClientSdkInstance.unsubscribe**
- Added **WalletCardTypeEvent**, **WalletCardTypeSubscriber**, **WalletCardTypeCard**, **WalletCardTypeWallet**, **WalletCardTypeFunding**, **WalletCardTypeSideEffect** types
- Added **totalPriceStatus** (TOTAL_PRICE_STATUS_FINAL, TOTAL_PRICE_STATUS_ESTIMATED) to **googlePayButtonParams** in the **InitConfig** interface

**1.34.0**

Added **Click to Pay** support:
- Added **ClickToPay** to the **PayableEntity** enum
- Added **clicktopay** to the **entity** field of **MountedMessage** event
- Added **clicktopay** to the **name** field of **InteractionMessage** event
- Added **clickToPayButtonParams** (enabled, height, saveRecognitionToken, supportedCardNetworks) to the **InitConfig** interface

**1.33.0**

Added **UPI** payment method support:
- Added **Upi** to the **PayableEntity** enum
- Added **upi** to the **entity** field of **MountedMessage** event
- Added **upi** to the **name** field of **InteractionMessage** event
- Added **upiButtonParams** (containerId, enabled, height, resetEnabled, type) to the **InitConfig** interface

**1.32.0**

Added **reset mode** support for APM buttons' modals:
- Added **ResetRequested** to the **InteractionType** enum (emitted via the existing **InteractionMessage** event)
- Added **resetEnabled** flag to **pixButtonParams**, **pixQrButtonParams**, **pixAutomaticoButtonParams**, and **blikButtonParams** in the **InitConfig** interface

**1.31.0**

Added **Pix Automático** support:
- Added **PixAutomatico** to the **PayableEntity** enum
- Added **pix-automatico** to the **entity** field of **MountedMessage** event
- Added **pix-automatico** to the **name** field of **InteractionMessage** event
- Added **pixAutomaticoButtonParams** to the **InitConfig** interface

**1.30.0**

Added **CashApp** support:
- Added **CashApp** to the **PayableEntity** enum
- Added **cashapp** to the **entity** field of **MountedMessage** event
- Added **cashapp** to the **name** field of **InteractionMessage** event
- Added **cashAppButtonParams** to the **InitConfig** interface

**1.29.0**

Added **cardHolderPlaceholder** and **cardHolderLabel** to the **formParams** of **InitConfig** interface

**1.28.0**

Fixed buttons visibility `enabled` type for **applePayButtonParams**, **paypalButtonParams** and **card** form

**1.27.0**

Added **Pix QR** support:
- Added **PixQr** to the **PayableEntity** enum
- Added **pix-qr** to the **entity** field of **MountedMessage** event
- Added **pix-qr** to the **name** field of **InteractionMessage** event
- Added **pixQrButtonParams** to the **InitConfig** interface

**1.26.0**

Added **mbway** support:
- Added **Mbway** to the **PayableEntity** enum
- Added **mbway** to the **entity** field of **MountedMessage** event
- Added **mbway** to the **name** field of **InteractionMessage** event
- Added **mbwayButtonParams** to the **InitConfig** interface

**1.25.0**

Added **blikButtonParams** to the **InitConfig** interface

**1.24.0**

Added **pageClose** type to the **InteractionType** enum

**1.23.0**

Added **bizumButtonParams** to the **InitConfig** interface

**1.22.0**

Added **pixButtonParams** to the **InitConfig** interface

**1.21.0**

Added **cardCategory** to the **card** field of **Card** event

**1.20.0**

Added **pix** to the **name** field of **MountedMessage** event and to the **PayableEntity** enum

**1.19.0**

Added **pix** to the **name** field of **InteractionMessage** event

**1.18.0**

Added **binCountry** to the **card** field of **Card** event

**1.17.1**

Added **applyCoupon** type declaration to **ClientSdkInstance** interface

**1.17.0**

Added the ability to override the **SDK** script `src`.

**1.16.0**

Added **descriptor** to the **order** field of **Success** and **Fail** events

**1.15.1**

Updated README.md

**1.15.0**

Added new fields to the **Card** event: **bin**, **cardType**, **bank**

**1.14.0**

Added **Paypal** to **formParams.cardBrands** to enable the PayPal icon to be displayed among the supported card brands on the Payment Form 

**1.13.0**

Added **CardBrandIconStyle** to **ResignFormAppearance** to allow card brand icon customization on the Resign form

**1.12.0**

Added **priceBreakdown.taxRate** float to **PaymentDetails** event

**1.11.1**

Fix incorrect build

**1.11.0**

**ApplePay** js integration (see [ApplePay](https://docs.solidgate.com/payments/integrate/payment-form/apple-pay/))

**PaymentDetails** event (see [PaymentDetails](https://docs.solidgate.com/payments/integrate/payment-form/form-events/#payment-details))

**1.10.1**

Added `paypalButtonParams` to the `InitConfig` interface to allow the PayPal button to be enabled and configured. See more: https://docs.solidgate.com/payments/integrate/payment-form/paypal-button/ 

***

**1.10.0**

Added PayPal support to the Payment Form

- Extend an existing SDK events with the `paypal` entity: `mounted`, `success`, `fail`, `submit`, `interaction`;
- Extended `orderStatus` with `entity: PayableEntity` and added the `APMOrderStatus` interface to the order status event's `response` property.
- Added the `APMOrderStatus` interface corresponding to APM payments. For more information, see: https://api-docs.solidgate.com/#tag/Alternative-payment-methods/operation/webhook-apm-order-status

***

**1.9.0**

SSR compatability

***

**1.8.1**
Update Order Status error interface:
 - `error.message: string` -> `error.messages: string[]`

***

**1.8.0**

Add new card brands to `InitConfig.formParams.cardBrands`:

- Rupay
- BC Card
- UnionPay
- Dankort
- GPN Card
- Troy
- Thai Payment Network
- MADA
- Bancontact
- Interac
- Bajaj

***

**1.7.0**

- Added **resign** form initialization method and corresponding types
- Updated ```UpdateConfig```  type to enable support for the partial form update

***

**1.6.2**

Added labels, placeholders types, fixed error type

***

**1.6.1**

Moved mirror repository to github, fix README.MD link to new documentation

***

**1.6.0**

Added  **Cartes Bancaires** card brand support

***

**1.5.1**

Removed **mir** card brand support

***

**1.5.0**

Added **formParams.buttonType** config param

You may use it to set **continue** button type
```typescript
import { FormButtonType } from '@solidgate/client-sdk-loader'

initConfig.formParams.buttonType = FormButtonType.Continue
```

***

**1.4.0**

Added **formParams.autoFocus** config param

***

**1.3.3**

Added license

***

**1.3.0**


- Added **AdditionalFields** enum
- Fixed types which controlling labels visibility (like **initConfig.formParams.cardNumberLabel**)
- Deprecated **initConfig.allowedAdditionalFields** usage
- Added **CardMessage** event

***

**1.2.0**

Added **CardHolder** as additional field

You may use it in order to restrict additional field visibility with only specified in config
```typescript
import { AddtitionalField } from '@solidgate/client-sdk-loader'

initConfig.allowedAdditionalFields = [AdditionalField.CardHolder, AddtitionalField.Pin]
```

