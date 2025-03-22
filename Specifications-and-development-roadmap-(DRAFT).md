Description:  
Lockbox messenger is a security focused chat messenger. It takes a lot of inspiration from Signal.  
The main goal is to learn about encryption and secure connections between client and server.  
Desired outcome is a simple messaging app with possibility to create account, add contacts, and chat with them using security protocol such as Signal protocol and sealed sender.

Used tech stack:
 * client: React Native
 * server: Actix Web
 * database: SQLCipher

Definition of done:

UI:
 * chat list
 * chat view
 * chat info/settings
 * own profile/settings
 * recipient profile
 * login screen with registration

Client:
 * form encryption with recipient
 * api-client for communicationg between client and server
 * add contacts
 * settings page
 * secure storage for chats and user info
 * destroy messages with time to live or burn-on-read timer
 * login and register functionality

Server:
 * websocket implementation
 * send messages to recipient with 2 week TTL
 * store user info securely

Connections and security:
 * end to end encryption with signal encryption
 * sealed sender
 * https connection between server and client
 * client authenticity check from server
 * 256 bit AES encryption in server database
