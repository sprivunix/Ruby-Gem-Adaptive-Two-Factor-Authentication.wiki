Here is the list of Methods which you can use to make API calls to Spriv to manage users.

Instantiate your Spriv client like, 

`spriv_client = Spriv::Client.new`

1. **add_user_to_company** :
  Add a single user to your company. Upon successful completion you will get the ID of the new user. Later you can use this ID to send pairing SMS to that user.

**Options**:
  * strAccount(_string_) - User Login
  * nClientID(_integer_) - User Company ID
  * strFirstName(_string_) -  User's first name
  * strLastName(_string_) - User's last name
  * strEmail(_string_) - User's email address
  * strMobilePhone(_string_) - Account’s mobile phone number
  * bAsHTML(_boolean_) - true
  * strPersonID(_string_) - user ID on your company system
  * nStatusID(_integer_) - should be 1
  * nStatusTimeout(_integer_) - should be 0
  * bPaired(_boolean_) - true
  * bLockedOut(_boolean_) - false

**Usage** : 
  `spriv_client.add_user_to_company(options)`

2. **update_company_end_user** :  Use this method to update a single user.

**Options**:
  * strAccount(_string_) - User Login
  * nClientID(_integer_) - User Company ID
  * lID(_integer_) - User unique ID 
  * strFirstName(_string_) -  User's first name
  * strLastName(_string_) - User's last name
  * strEmail(_string_) - User's email address
  * strMobilePhone(_string_) - Account’s mobile phone number
  * bAsHTML(_boolean_) - true
  * strPersonID(_string_) - user ID on your company system
  * nStatusID(_integer_) - should be 1
  * nStatusTimeout(_integer_) - should be 0
  * bPaired(_boolean_) - true
  * bLockedOut(_boolean_) - false

**Usage** : `spriv_client.update_company_end_user(options)`

3. **delete_end_user_from_company** :  Use this method to delete a single user.

**Options**:
  * lID(_integer_) - User uniq ID sent in response by Spriv

**Usage** : `spriv_client.delete_end_user_from_company(options)`


