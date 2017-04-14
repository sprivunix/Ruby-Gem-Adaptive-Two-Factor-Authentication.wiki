Here is the method which you can use to pair your devise first time.

Instantiate your Spriv client like `spriv_client = Spriv::Client.new`

1. **send_invitation** :  Send a paring SMS to a Spriv user. You must call add_user_to_company method before calling this API. If a user is already paired to the system, calling to this API will unpair the user in addition to sending SMS.

**options**: 

* lID(_integer_) - User unique ID 

**Usage** : `spriv_client.send_invitation(options)`
