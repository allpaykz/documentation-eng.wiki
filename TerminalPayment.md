<img src="http://www.plantuml.com/plantuml/svg/pPJHQjHG48RlprCCzQQ5DWyWA0MxYA2r5xv0gAiLrrPhUk5TarKZBBBYlKfzWjErqTZjdhx2Fs_aVqwYkuaIB5BmeakOC_FF_DyCNN-UnFl9mPE1MS8HIaqrGu4pMC4xVE7dZ06xZFSwMbcIjUiI3mPFunToLRPt-jkF1TzWSQw7S9gQ-csDQN-XDjTmZ4vGQ6OkF0L_cpFixYLzsN_qS2UHlGS_ywx4pmvYWm-mcgF43DPtOsCSiypYE8nmgaFHB0HcNfE1rymkJN_tldZTYnjazeAzLGa5bas6cifMRtFZrkRDVpUzh6bL6KfAd5BZck2S_av2vqDyvHSL-LZuXocixyQmNUb25aNHxqHql40kk1cnIq1A4-Feqdbr3uoFpQsoMJKx7Dlb0OED38wOLE0aj9ZKIVhIuoFEqfFrOPQCLWKJZrXOMGJhhmBQ4cUqNfYGDqN9aArEHghLu7l0JWdVJ_GjMpdwTa86Zdyr0FfimAaicMfhcjMhrAozJ1t_-M2zyOQcZWHs3jnGOChYK1GqzKsdug-L_i_7YayLKytdnoYQU-PjWgqEZZI6zMcuophV6tVlRDtktUjjHARJnUSs_jQY5irHb-CN33O6N-SN_wV_0000"
     title="Sequence diagram"
     alt="Sequence diagram">

### General principles of payment method in terminal operations

Upon receipt of the first request for a drink, PENDING will be returned. This status means that it is still necessary to carry out all the necessary business validations, having prepared the transaction and blocked the money in the sender's account.
In this status, the payment is usually 5-10 seconds. In case of force majeure (the money in the sender’s account ran out) - the payment may hang until the administrator replenishes the money and a second processing attempt is made (which may take several hours). Also, if necessary (force majeure), the allpay administrator can cancel any transactions for which the system has not yet responded with the status completed (for example, again if there is no money in the sender’s account).
Canceled transactions will never be completed and completed will never become canceled.

Thus, to make a payment, the agent system must re-send the same request for pay until the allpay system responds with a final status that may or may not be successful.
The transaction on the side of allpay will not complete until it responds with the status "completed" to the request of the pay agent system. For example, if a transaction has passed all the necessary validations, but does not receive confirmation from the agent (for example, the request has expired in the agent system due to long processing under the force majeure circumstances described above), then the transaction will continue to hang pending a repeated request or cancellation by admin allpay. There is no automatic timeout rejection.

#### Request

In all operations, a field with the technical name RRN is expected - this is the terminal's transaction number. Technical field name: rrn, must be unique in the merchant context. In other words, rrn + requester (login in the allpay system created under this agent) is unique in the allpay system
If a payment with a pair of RRN + requester already exists in our system - we return the status of the payment that already exists with us. If not, it creates a transaction pending. Therefore, it is necessary to re-request status to the bitter end.
If after the first request pei managed to block funds on the allpay side, but requests for funds on this uncompleted transaction will not come to allpay for more than a day, such a transaction will be rejected and the subsequent call will return fail (this can be if the agent system calls money and "forgets "about the transaction).

#### Response

The response contains the response status and an optional reason.

The status can be one of:

 - fail(+ reason. The reason is only for logs. There may be a technical description and / or hash stackraet and so on. This is not for the user.) - the payment ended in error, the money has not been transferred and the status will never change for this payment under this GUID. Final status
 - pending - need to repeat the payment again while it is being processed. Not final status
 - succeeded - the payment is completed, the money has been transferred (or will soon be transferred and available), the status will also not change according to this GUID. Final status.

In any other case (for example, they could not reach us, or our balancer responded to you status 500 for some reason) to assume that the answer is = pending.


### List of available operations

For terminals, there are the following APIs:

- [Purse replenishment](TerminalPaymentCashIn)
- [Payment by VostokPlat](TerminalPaymentVostokPlat)
- [Payment by terminal number](TerminalPaymentPayForGoods)
