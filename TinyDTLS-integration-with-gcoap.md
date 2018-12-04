#### Current status - 4.12.2018

##### work by rfuentess

Two parts API secure_sock and TLSMAN:
- [sock_secure (old: secure_sock)](https://github.com/RIOT-OS/RIOT/issues/7397): sits on top of sock and uses TLSMAN to abstracts which dtls implementation are used (tinydtls, wolfssl)  
  + [last update 22 May](https://github.com/RIOT-OS/RIOT/issues/7397#issuecomment-391048439):
    * sock_secure should be integrated into sock as optional (like sock_async)
    * modifications to current modules (e.g. gcoap) should be minimum
  + [PR #9450](https://github.com/RIOT-OS/RIOT/pull/9450): working test with nanocoap, gcoap partially working.
- [TLSMAN](https://github.com/RIOT-OS/RIOT/issues/7649): abstracts away the underlying SSL/TLS implementation so that it is transparent to the users
  + [PR #9066](https://github.com/RIOT-OS/RIOT/pull/9066)
  + [comment from kb2ma](https://github.com/RIOT-OS/RIOT/pull/9450#issuecomment-413820947):
  > with current (17.8.2018) form of sock_secure, it is hard to integrate with gcoap

##### work by kb2ma

>  [tdsec](https://github.com/kb2ma/RIOT/tree/sock/tdsec), as a kind of 'simplest possible' sock wrapper for tinydtls to work with gcoap.

- is an tinydlts-based adapter for sock
#### things to read on

- gcoap event loop
- sock_async
- generic sock
- synchronous handling in application

 

