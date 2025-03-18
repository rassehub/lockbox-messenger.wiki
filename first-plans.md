frontend: React Native

backend: Rust with Actix framework

database: SQLite

target OS: Android

planned features:
* 1 to 1 conversations
* home navigation
* chat list
* profile/settings page

possible features:
* self destructing messages
* group chats
* passkeys, possibly with option to have no password at all
* possibility to create account with no personal information

security measurements:
* double ratchet algorithm, possibly using the whole signal protocol
* no conversations are held in server side
* minimal information on server making it hard to identify users