As an anonymous user, I want to generate an order using a coupon, so I can get a discount

* On each of the checkout steps (Customer Information, Shipping method, Payment method), under the list of products, there is a text field with “Coupon code” placeholder and “Apply” button next to it
* By default, the “Coupon code” field is empty and the “Apply” button is inactive
* After a coupon is added, it is attached below with the message “Coupon is valid” and the “Remove” button appears which allows to remove coupon and reset the price
* If a product already has another discount, it is displayed, but after coupon is applied, the discount is calculated from the start price.
* Discount, Taxes, Total values are changed correspondingly when a coupon is added/removed
* If the coupon code was entered incorrectly, display error “This code did not match any active coupon. Was it entered correctly?” 
* After a coupon is applied, the discount is reflected on all the items from the list
* Discount is reflected on the final order info page, after the payment








Given I am an anonymous user<br/>
And   I add some products to the cart<br/>
And   I open the cart page<br/>
And   I click “Checkout”<br/>
When  I apply coupon code on Customer information step<br/>
Then  I expect that the values of Discount, Taxes and Total are changed correspondingly<br/>
When  I remove coupon code on Customer information step<br/>
Then  I expect that the values of Discount, Taxes and Total are returned back<br/>
When  I apply coupon code on Customer information step<br/>
And   I fill out the customer info form<br/>
And   I fill out the shipping form<br/>
And   I fill out the payment method form<br/>
And   I finish the order<br/>
Then  I see the coupon discount on the order information page