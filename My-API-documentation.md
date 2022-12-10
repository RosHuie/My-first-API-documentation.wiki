Welcome to the My-first-API-documentation wiki!
# Testing the STRIPE API
# Introduction
The STRIPE API provides a number of functions in online banking
# Connection
You can access the STRIPE API via the URL https://api.stripe.com/. For full access you should sign up for a user account.
# Authentication
To use the API in test mode you should first generate an API key to authenticate a request.
## To generate a key
Connect to https://dashboard.stripe.com/test/dashboard
* Click on Developers
* Click on API Keys
* Click on Reveal Key
* Click on the generated key to copy
## Authentication in STRIPE
The STRIPE API supports the bearer key
Authentication to the API is performed via HTTP Basic Auth. Provide your API key as the basic auth username value. You do not need to provide a password.
You can authenticate using the bearer key (e.g., for a cross-origin request), use -H "Authorization: Bearer sk_test_51MDBKrGi6eLdrSoLK58c7IjiP1tlXVzkCBcWVFA0v3rkcTJkDHGgfItGkEZv0yaNHbYl30cimq3E7Ih6aiB8d3ns00fn5EkX7p"
Enter the token {{secret_key}}

