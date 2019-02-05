### Description of the interaction for payment through terminals - payment by VostokPlat

Address on [beta](http://beta.allpay.kz/allpay-public-soap/transaction-management/v1.1?wsdl) and [prod](http://mfs.allpay.kz/allpay-public-soap/transaction-management/v1.1?wsdl)

#### 1.1.Sample request to check the subscriber's status(vostokPlatCheck)

To check the status of the subscriber, the Terminal sends a subscriber status verification request containing the following information:

- personal account number in “Department of housing and communal services of EKR” LLP (technical field name: utilityAccountNumber);
- Telephone number (technical field name: userName).

Request example:

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ns="http://www.allpay.kz/mfs/soap/TransactionManagement/1.1">
   <soapenv:Header/>
   <soapenv:Body>
      <ns:vostokPlatCheck>
         <!--Optional:-->
         <VostokPlatCheckRequest>
            <header>
               <!--Optional:-->
               <lang>ru</lang>
               <timestamp>?</timestamp>
               <requester>?</requester>
               <!--Optional:-->
               <token>?</token>
            </header>
            <userName>?</userName>
            <utilityAccountNumber>?</utilityAccountNumber>
         </VostokPlatCheckRequest>
      </ns:vostokPlatCheck>
   </soapenv:Body>
</soapenv:Envelope>
```

#### 1.2. An example of a system response to a request to check the subscriber’s status(vostokPlatCheck)

Positive response contains the following data:

- Name of apartment owner (technical field name: flatOwnerFullName);
- apartment address (technical field name: flatAddress);
- amount of debt or overpayment as of the first calendar day of the month (technical field name: atMonthStartAmount);
- date of subscriber status check (technical field name: debtOverpaymentDate);
- amount of accrual in the current month (technical field name: monthlyAmount);
- payment amount in the current month (technical field name: currentMonthPaymentAmount);
- payment amount (technical field name: currentAmount);
- maximum allowable payment amount (technical field name: availableAgentBalance).

<br/>
Based on the data received in the response, the Agent must show the Payer in the terminal the following information:

No. of personal account in LLP "Department of housing and communal services VKO" [utilityAccountNumber]

Apartment owner: [flatOwnerFullName]

Apartment address: [flatAddress]

[Debt/Overpayment] at [01.MM.YYYY] is [atMonthStartAmount] tg. // The [Debt / Overpayment] field displays either the word “Debt” if the amount of atMonthStartAmount is greater than zero, or the word “Overpayment” if the amount of atMonthStartAmount is less than or equal to zero. The [01.MM.YYYY] field displays the date of the first day of the month debtOverpaymentDate, for example, 01.02.2018.

The accrual in [MM.YYYY] is [monthlyAmount] tg. // In the [M.M.YYYY] field, the current month is displayed in text form according to the debtOverpaymentDate date, for example, “February 2018”.

The payment in [MM.YYYY] is [currentMonthPaymentAmount] tg. // In the [M.M.YYYY] field, the current month is displayed in text form according to the debtOverpaymentDate date, for example, “February 2018”.

The amount payable is [currentAmount] tg.

<br/>
The agent must check that the amount to be credited to the personal account does not exceed the availableAgentBalance.

<br/>
<br/>
A negative answer contains a standard soapFault with text to be shown to the payer in the detail field -&gt; userMessage, see example below:

```xml
<soap:Envelope xmlns:soap=&quot;http://schemas.xmlsoap.org/soap/envelope/&quot;>
    <SOAP-ENV:Header xmlns:SOAP-ENV=&quot;http://schemas.xmlsoap.org/soap/envelope/&quot;/>
    <soap:Body>
        <soap:Fault>
            <faultcode>soap:Client</faultcode>
            <faultstring>cy.com.netinfo.netteller.exception.account.AccountNotFoundException</faultstring>
            <detail>
                <developerMessage xmlns=&quot;http://www.allpay.kz/mfs/soap/TransactionManagement/1.1&quot;>cy.com.netinfo.netteller.exception.account.AccountNotFoundException</developerMessage>
                <userMessage xmlns=&quot;http://www.allpay.kz/mfs/soap/TransactionManagement/1.1&quot;>ЛицевойсчетвТОО «ЖЭУВКО» ненайден</userMessage>
            </detail>
        </soap:Fault>
    </soap:Body>
</soap:Envelope>
```

```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Header xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/"/>
   <soap:Body>
      <soap:Fault>
         <faultcode>soap:Client</faultcode>
         <faultstring>Header https://allpay.kz certificateNumber not provided</faultstring>
         <detail>
            <developerMessage xmlns="http://www.allpay.kz/mfs/soap/TransactionManagement/1.0">javax.xml.soap.SOAPException</developerMessage>
            <userMessage xmlns="http://www.allpay.kz/mfs/soap/TransactionManagement/1.0">Header https://allpay.kz certificateNumber not provided</userMessage>
            <stackHash xmlns="http://www.allpay.kz/mfs/soap/TransactionManagement/1.0"/>
         </detail>
      </soap:Fault>
   </soap:Body>
</soap:Envelope>
```

Positive response:

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ns="http://www.allpay.kz/mfs/soap/TransactionManagement/1.1">
   <soapenv:Header/>
   <soapenv:Body>
      <ns:vostokPlatCheckResponse>
         <!--Optional:-->
         <return>
            <header>
               <userMessage>?</userMessage>
               <developerMessage>?</developerMessage>
               <status>?</status>
               <timestamp>?</timestamp>
            </header>
            <vostokPlatAccountNumberInfo>
               <!--Optional:-->
               <flatOwnerFullName>?</flatOwnerFullName>
               <!--Optional:-->
               <flatAddress>?</flatAddress>
               <!--Optional:-->
               <atMonthStartAmount>?</atMonthStartAmount>
               <!--Optional:-->
               <debtOverpaymentDate>?</debtOverpaymentDate>
               <!--Optional:-->
               <monthlyAmount>?</monthlyAmount>
               <!--Optional:-->
               <currentMonthPaymentAmount>?</currentMonthPaymentAmount>
               <!--Optional:-->
               <currentAmount>?</currentAmount>
            </vostokPlatAccountNumberInfo>
            <availableAgentBalance>?</availableAgentBalance>
         </return>
      </ns:vostokPlatCheckResponse>
   </soapenv:Body>
</soapenv:Envelope>
```

#### 2.1. Request example transfer payment(vostokPlatPay)

To transfer the payment made by the subscriber, the system sends a request containing the following information:

 - personal account number in “ZHEU VKO” LLP (technical field name: utilityAccountNumber);
 - mobile phone number (technical field name: userName);
 - amount to be credited to the personal account (technical name of the field: amount);
 - amount of funds accepted from the payer, including commission (technical field name: fullAmount);
 - terminal transaction number (technical field name: rrn, must be unique in the context of the merchant. In other words, rrn + requester - we are unique);
 - payment date (technical field name: valueDate);

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ns="http://www.allpay.kz/mfs/soap/TransactionManagement/1.1">
   <soapenv:Header/>
   <soapenv:Body>
      <ns:vostokPlatPay>
         <!--Optional:-->
         <VostokPlatPayRequest>
            <header>
               <!--Optional:-->
               <lang>ru</lang>
               <timestamp>?</timestamp>
               <requester>?</requester>
               <!--Optional:-->
               <token>?</token>
            </header>
            <userName>?</userName>
            <utilityAccountNumber>?</utilityAccountNumber>
            <amount>?</amount>
            <fullAmount>?</fullAmount>
            <rrn>?</rrn>
            <valueDate>?</valueDate>
         </VostokPlatPayRequest>
      </ns:vostokPlatPay>
   </soapenv:Body>
</soapenv:Envelope>
```

#### 2.2. An example of a system transfer response(vostokPlatPay)

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ns="http://www.allpay.kz/mfs/soap/TransactionManagement/1.1">
   <soapenv:Header/>
   <soapenv:Body>
      <ns:vostokPlatPayResponse>
         <!--Optional:-->
         <return>
            <header>
               <userMessage>?</userMessage>
               <developerMessage>?</developerMessage>
               <status>?</status>
               <timestamp>?</timestamp>
            </header>
            <terminalPaymentTransactionStatus>?</terminalPaymentTransactionStatus>
            <!--Optional:-->
            <reason>?</reason>
         </return>
      </ns:vostokPlatPayResponse>
   </soapenv:Body>
</soapenv:Envelope>
```

xsd can be found [here](https://github.com/allpaykz/allpay-public/tree/develop/allpay-public-soap/allpay-public-soap-common/src/main/resources/xsds/v1_0)
