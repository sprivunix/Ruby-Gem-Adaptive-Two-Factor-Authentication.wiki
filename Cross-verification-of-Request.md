Once you use any of the first three login methods except TOTP, it will return response with an ID. You have to use this ID to verify the response. 

Here is the ruby version of it.

Make a Spriv client first.

spriv_poller = Spriv::Poller.new

**get_decision(id)** : Get decision from authentication server using ID taken from response.

**Usage** spriv_poller.get_decision(response['ID'])

There are three possible responses returned by server.

1. **{"Decision": -1}** - (Time Out) - The API is GET; The service at Azure gets the Key+Secret+Transaction ID; ONLY once Spriv send it to Azure. so if you try to authenticate at any time before Spriv sent the information to Azure the decision will be -1

2. **{"Decision": 1}** - (Authentication Success) - If response ID is correct than this service will return 1 which means authentication done successfully.

3. **{"Decision": 3}** - (Authentication Failure) - If response ID is incorrect than this service will return 3 which means authentication gets failed.


