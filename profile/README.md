# oldh.at

oldh.at is a one-time pad (OTP) encryption framework.

OTP encryption is the only cipher mathematically proven to be perfectly secure (also called "information-theoretic security").

A one-time pad works by XORing each bit of plaintext with a truly random key of equal length. 

If the key is:

* Truly random (not pseudo-random)
* At least as long as the message
* Never reused
* Kept completely secret

-then the ciphertext reveals zero information about the plaintext. 

Every possible message of that length is equally likely, so even with infinite computing power or quantum computing, an attacker cannot do better than guessing.

The theory was proven by Claude Shannon in 1949 — it's not just "very hard" to break; it's impossible in the information-theoretic sense.
