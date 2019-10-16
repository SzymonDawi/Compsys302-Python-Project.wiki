# System features
The client gave me three main issues/requirements for the system to meet, these were; privacy, trust, and consent.
The final system meets these requirements. To tack the privacy aspect of the recommendation the final system doesn't store any sensitive information in plain text, in addition usernames and passwords are not stored when logging. All private messages are encrypted with unique public and private keys. When moving to another web client the private keys are encrypted with a password that is not stored anywhere, this makes sure that the user signing in is the one with the password. However, if someone else gets a hold of that password there is no system implemented to stop them. 

The user can trust that every message in the database comes from who it says, every message signature sent is verified with the login server. So any message inside the database will have been authenticated. However, this can also be exploited as anyone with root access to the login server could forge a signature, or a username/pubkey pair.    

The system can handle meta messages, these messages are interpreted to be a command. They can be used to favourite messages, block messages, block users, block words, and favourite users. This gives the user flexibility on filtering the content that they want to see.

