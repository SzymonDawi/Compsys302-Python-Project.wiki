# Protocol Security
The protocol are secure as when ever something is transmitted it is signed with a private key. Anyone who receives the data can check if the signature is valid. This allows the users to check if someone is trustworthy. The login server does not store private keys so there is no one point of failure in that regard. However, the protocol has one major weakness which is that if someone can compromise the login server they can pretend to be whoever they want. This can be done by adding a username/pubkey pair into the login servers database, other web clients would think that this username/pubkey combo is valid. 

# Web Client Security
My web client protect the user from sql injection and JavaScript injection attacks, this keeps the data and the user experience safe. However there is a large flaw in my client design, a malicious party could intercept a sent message and change the message. My web client does not check the authenticity of messages. 

# Login server Security
The login server is the main point of failure in regards to user trust, if someone were to get access to the login server they could authenticate any username/pubkey combo and act like any user.  