# Public Members
## Constructor/Desctructor
|Return|Function|Arguments|Descirption|
|:-|:-|-|-|
|`void`|`MySQL`|`NetworkInterface*` : Your network interface, `char*` : The server IP Address|Creates MySQL Object and TCP socket|
|`void`|`~MySQL`|`void`|Closes MySQL session and TCP socket|

## Prototypes
|Return|Function|Arguments|Descirption|
|:-|:-|-|-|
|`bool`|`connect`|`char*` : username, `char*` password|Creates MySQL session|
|`bool`|`disconnect`|`void`|Closes MySQL session|
|`TypeDef_Database*`|`query`|`const char*` : Query, `TypeDef_Database*` : Database|Send query and expect table in return|
|`bool`|`query`|`const char*` : Query|Send query and expect OK_PACKET to be sent from server|
|`void`|`printDatabase`|`TypeDef_Database*`  : Database|Print stored **SELECT \*** result|