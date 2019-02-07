### Payment through terminals interaction description - withdrawal via client token

Address on [alpha](http://alpha.allpay.kz/allpay-public-soap/CashOutTransactionManagementService?wsdl), [beta](http://beta.allpay.kz/allpay-public-soap/CashOutTransactionManagementService?wsdl) and [prod](http://mfs.allpay.kz/allpay-public-soap/CashOutTransactionManagementService?wsdl)

### 1.1 An example of a request to verify the possibility of a transaction (checkCashOut)

For verification, the Terminal sends a transaction verification request containing the following information:

* client phone number (field name: fromUserName);
* amount (field name: amount).

The amount field is optional. If the amount is transferred, this amount is used during validation, otherwise the minimum amount of 200 KZT is used.

Request example:
```
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ns="http://www.allpay.kz/mfs/soap/CashOutTransactionManagement/1.1">
   <soapenv:Header/>
   <soapenv:Body>
      <ns:checkCashOut>
         <!--Optional:-->
         <CashOutCheckRequest>
            <header>
               <!--Optional:-->
               <lang>ru</lang>
               <timestamp>2019-01-09T11:20:22.414+06:00</timestamp>
               <requester>20538090</requester>
               <!--Optional:-->
               <token>?</token>
            </header>
            <fromUserName>71239877788</fromUserName>
            <!--Optional:-->
            <amount>100</amount>
         </CashOutCheckRequest>
      </ns:checkCashOut>
   </soapenv:Body>
</soapenv:Envelope>
```

### 1.2 An example of a response to the verification of the possibility of a transaction (checkCashOut)

A positive response contains status equal to 0. Example:

```
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
   <soap:Body>
      <ns2:checkCashOutResponse xmlns:ns2="http://www.allpay.kz/mfs/soap/CashOutTransactionManagement/1.1">
         <return>
            <header>
               <userMessage>Done</userMessage>
               <developerMessage>Ok</developerMessage>
               <status>0</status>
               <timestamp>2019-01-21T10:48:11.564+06:00</timestamp>
            </header>
         </return>
      </ns2:checkCashOutResponse>
   </soap:Body>
</soap:Envelope>
```

A negative answer is a standard soapFault answer. Example:
```
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
   <soap:Body>
      <soap:Fault>
         <faultcode>soap:Client</faultcode>
         <faultstring>cy.com.netinfo.netteller.exception.account.AccountNotFoundException</faultstring>
         <detail>
            <developerMessage xmlns="http://www.allpay.kz/mfs/soap/CashOutTransactionManagement/1.1">cy.com.netinfo.netteller.exception.account.AccountNotFoundException</developerMessage>
            <userMessage xmlns="http://www.allpay.kz/mfs/soap/CashOutTransactionManagement/1.1">cy.com.netinfo.netteller.exception.account.AccountNotFoundException</userMessage>
            <stackHash xmlns="http://www.allpay.kz/mfs/soap/CashOutTransactionManagement/1.1"/>
         </detail>
      </soap:Fault>
   </soap:Body>
</soap:Envelope>
```

### 2.1  An example of a withdrawal request (createCashOut)
For withdrawal, the Terminal sends a request containing the following information:

* client phone number (field name: fromUserName);
* amount (field name: amount).
* RRN (field name: GUID)
* client’s token (field name: token)
The request has two fields called token, you only need to fill the field in the main body CashOutRequest. The token field in the header is optional.

Example:
```
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ns="http://www.allpay.kz/mfs/soap/CashOutTransactionManagement/1.1">
   <soapenv:Header/>
   <soapenv:Body>
      <ns:createCashOut>
         <!--Optional:-->
         <CashOutRequest>
            <header>
               <!--Optional:-->
               <lang>ru</lang>
               <timestamp>2019-01-18T11:20:22.414+06:00</timestamp>
               <requester>20538090</requester>
               <!--Optional:-->
               <token>?</token>
            </header>
            <fromUserName>71239877788</fromUserName>
            <amount>80</amount>
            <GUID>AL-2383-test-local-gera-06</GUID>
            <token>745108</token>
         </CashOutRequest>
      </ns:createCashOut>
   </soapenv:Body>
</soapenv:Envelope>
```
### 2.2 An example of a withdrawal response (createCashOut)
A positive response contains the status with the technical field name terminalPaymentTransactionStatus. Example:

```
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
   <soap:Body>
      <ns2:createCashOutResponse xmlns:ns2="http://www.allpay.kz/mfs/soap/CashOutTransactionManagement/1.1">
         <return>
            <header>
               <userMessage>Done</userMessage>
               <developerMessage>Ok</developerMessage>
               <status>0</status>
               <timestamp>2019-01-21T11:01:56.316+06:00</timestamp>
            </header>
            <terminalPaymentTransactionStatus>PENDING</terminalPaymentTransactionStatus>
         </return>
      </ns2:createCashOutResponse>
   </soap:Body>
</soap:Envelope>
```

A negative answer is a standard soapFault answer. Example:
```
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
   <soap:Body>
      <soap:Fault>
         <faultcode>soap:Client</faultcode>
         <faultstring>Token is illegal</faultstring>
         <detail>
            <developerMessage xmlns="http://www.allpay.kz/mfs/soap/CashOutTransactionManagement/1.1">cy.com.netinfo.netteller.exception.credential.TokenNotFoundException</developerMessage>
            <userMessage xmlns="http://www.allpay.kz/mfs/soap/CashOutTransactionManagement/1.1">Token is illegal</userMessage>
            <stackHash xmlns="http://www.allpay.kz/mfs/soap/CashOutTransactionManagement/1.1"/>
         </detail>
      </soap:Fault>
   </soap:Body>
</soap:Envelope>
```
After the PENDING status, you need to repeat the request without changing the data until one of the final statuses comes: COMPLETED or DECLINED. The transaction is identified by the requester and GUID fields. The combination of these fields must be unique. If a new request occurs, but requester and GUID already exist in the system, the status of the existing payment will be returned in the reply. 

An example of a response to a repeated request with a successfully completed withdrawal:
```
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
   <soap:Body>
      <ns2:createCashOutResponse xmlns:ns2="http://www.allpay.kz/mfs/soap/CashOutTransactionManagement/1.1">
         <return>
            <header>
               <userMessage>Done</userMessage>
               <developerMessage>Ok</developerMessage>
               <status>0</status>
               <timestamp>2019-01-21T11:12:08.776+06:00</timestamp>
            </header>
            <terminalPaymentTransactionStatus>COMPLETED</terminalPaymentTransactionStatus>
         </return>
      </ns2:createCashOutResponse>
   </soap:Body>
</soap:Envelope>
```

You can find xsd [here](https://github.com/allpaykz/allpay-public/tree/develop/allpay-public-soap/allpay-public-soap-common/src/main/resources/xsds/v1_0)