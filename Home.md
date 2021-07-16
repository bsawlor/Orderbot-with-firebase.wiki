# Details

This app is for a deli and provides options for sub-size, toppings, drinks, salad, and dessert.  Additionally, it will provide a total before tax and the ability to pay with Paypal.

Once the order is complete, the user will see an estimate as to when the order will be ready for pickup.

If you add [/admin](https://sms-order-bot-assignment.herokuapp.com/admin) to the URL, you will see the current orders in the system with all relevant details in each order entry.

In the default firebase, or a new one if changed, under the realtime database section on the left is where the data will be visible once the app has been used to place a few orders.  

In there, the individual orders including relevant data such as current status, phone number, order id, address for delivery/payment among other details.

# Prep

In order to run this and capture the order data as desired, a new firebase app will need to be created, as well as a Paypal developer sandbox.

## For Firebase:

1. Create a web app on firebase
2. In the SDK configuration, copy everything in the firebaseConfig var
3. Replace everything in the firebase.js export default var/object. 


## For Paypal:

1. Create a mobile app
2. In the sandbox API credentials, copy the client ID


## To run the app:
 
1. The first time run `npm install`
2. `SB_CLIENT_ID=<put_in_your_client_id> npm start`