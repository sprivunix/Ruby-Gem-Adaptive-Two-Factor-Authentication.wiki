Here is the list of Methods which you can use to make API calls to Spriv to manage users.

Instantiate your Spriv client like spriv_client = Spriv::Client.new

**add_login** : Adaptive Two Factor Authentication - The fastest second factor authentication in the world. Upon login your user will get an authentication request sent to his phone, and have the option to Allow or Deny. If the user chooses to Allow Spriv may automate all future transaction if the same particular device fingerprint is identified near the phone.
options:

strEndUsername(string) - User Login
strPCFingerprint(string) - Your PC Identifier: Ex: MAC address or browser user agent
strIPAddress(string) - User IP address
strService(string) - The login subject Ex: Web Access
nMethod(integer) - should set to 1
bAsHTML(boolean) - Should set to false
Usage : spriv_client.add_login(options)

add_verification : Allow / Deny Push Notification - Present a custom message with an option to allow or deny. Spriv’s platform allows you to send an authentication message to the user with two options: Allow or Deny. Based on that, you can secure certain operations in your system. There is no option to automate Verification Request.
options

strEndUsername(string) - User Login
strPCFingerprint(string) - User PC Identifier: Ex: cookie, mac address, user agent
strIPAddress(string) - user IP address
strService(string) - The login subject Ex: Web Access
nMethod(integer) - should be 1
bAsHTML(boolean) - false
strMessage - 'Any custom message which you want to display on user's device screen'
Usage : spriv_client.add_verification(options)

**Two Way SMS Authentication** : This method is same as above(add_verification) but the only difference is nMethod value. It should be 2 for it.

**add_totp** : TOTP Authentication - Good old TOTP that we all are familiar with. Works just by having a battery in your mobile device. The TOTP authentication is using the username and the 6-digit code from Spriv’s mobile app. TOTP can be combined with AddLogin in order to provide a three-factor authentication that is as fast and has the same user intervention as other platforms provide for two-factor authentication.

**Options:**
* strEndUsername(string) - User Login
* strKey(string) - Authentication Key
* strIPAddress(string) - user IP address
* strService(string) - The login subject Ex: Web Access
* nMethod(integer) - should be 1
* bAsHTML(boolean) - false

Usage : spriv_client.add_totp(options)