# Challenges

## Design:


![](https://paygeon.github.io/platform-package/images/Group%2090.png)

### File Location:
[paygeon/components/InvoiceUploader/InvoiceUploader.tsx](https://github.com/Paygeon/platform-package/blob/main/paygeon/components/InvoiceUploader/InvoiceUploader.tsx)

### Tasks:
- Style the "Choose File" button
- Style the "Upload & Process" button

***

## Functionality:

### External Dependencies:
→ [payment.ts](https://paymint.com/documentation) 
→ [cryptoUtils.ts](https://coinmarketcap.com/api/documentation/v1/)

### File Location:
- [paygeon/components/InvoiceUploader/InvoiceUploader.tsx](https://github.com/Paygeon/platform-package/blob/main/paygeon/components/InvoiceUploader/InvoiceUploader.tsx)

- [paygeon/app/api/payment.ts](https://github.com/Paygeon/platform-package/blob/main/paygeon/app/api/payment.ts)

- [paygeon/app/utils/cryptoUtils.ts](https://github.com/Paygeon/platform-package/blob/main/paygeon/app/utils/cryptoUtils.ts)

### Tasks:
→ Take a photo feature
- Add a button to open the camera app just above the "Choose File" button
- Make sure you're able to upload the photo after taking it

→ Auto Convert Fiat prices to Crypto prices
- GET [quotes/latest](https://coinmarketcap.com/api/documentation/v1/#operation/getV2CryptocurrencyQuotesLatest) from the coinmarketcap.com api to convert the `amountWithFees` to `totalAmountInCrypto` (BTC, LTC, Dash)

```Typescript
// InvoiceUploader.tsx
const amountWithFees = calculatePaymentAmount(extractedData.amountDue);
setPaymentAmount(amountWithFees);
```

```Typescript
// cryptoUtils.ts
const totalAmountInCrypto = (Number(invoiceAmount) + Number(fees)) / cryptoPrice;
```

→ Generate address to send crypto
- After choosing the crypto to pay with, generate an address to send the crypto payments (each address should be correct for the coin chosen to pay with)
```Typescript
// payment.ts
async function generateCryptoAddress(coin: string, amount: number, callbackUrl: string): Promise<any> {
  try {
    const response = await fetch('GET https://btc.paymint.to/1BvBMSEYstWetqTFn5Au4m4GFg7xJaNVN2?callback=https://example.com/payment/12345', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ coin, amount, callbackUrl }),
    });
    return response.json();
  } catch (error) {
    throw new Error('Error generating address');
  }
}

export { generateCryptoAddress };
```

→ Notification of payment
- Once a payment has been submitted, a notification should be sent to the internal team with:
  - the amount to send (in fiat), 
  - the payor, 
  - the payee, 
  - the methods of payment accepted, 
  - the payees physical address, 
  - the payees bank account info, 
  - the payees email and phone, 
  - and the unique bill ID (or invoice ID)

- After sending payment, there should be a notification sent to the user via email and on screen like this example:
[User Notification Example](https://paygeon.github.io/platform-package/images/RPReplay_Final1715986709.mp4)


***

## Simplicity

### Tasks
→ Automate "Upload & Process"
- Remove the "Upload & Process" button and automatically trigger this action as soon as an image is uploaded 
- Simplify what the screen will display using the 'tesseract.js' package and the 'cryptoUtils.ts' function to only:
  - Payees Name
  - Total Amount (in fiat and crypto)
  - Due Date


***

## Common Sense

### Tasks
→ Document the process to set this feature up in a README.md file. This project will be open-source so it needs to be easily understood by all developers.

→ Add secret and environment variables for keys and other variables you find along the way
   