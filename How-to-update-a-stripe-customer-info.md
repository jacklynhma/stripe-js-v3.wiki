```
  def update
    Stripe.api_key = "sk_test_67VIDDWRpzE3Si7LeH3u4nD5"
    # user fills out an update form with a new credit card
    token = params[:stripeToken]
    # find the user that you want to update
    @user = User.last
    # grab the customer object in stripe
    customer = Stripe::Customer.retrieve(@user.token)
    # assign the card token to the user
    customer.source = token
    customer.save
    # the customer id does not change, since we are just updating their information,
    # you do not need to update anything in our database. 
  end
```