# [Key generation examples](http://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec.html)

A brief confusing convuluted overview of key generation parameters with a single concrete example. 

## [KeyPairGenerator](http://developer.android.com/reference/java/security/KeyPairGenerator.html)
The api entry for the KeyPair generator, this is important because it takes a SecureRandom as a initialization parameter. We will need to create a subclass of SecureRandom so that we can use our own number sequence as provided by the entropy gathered from the pebble. 

## [SecureRandom](http://developer.android.com/reference/java/security/SecureRandom.html)
The api entry for SecureRandom.

## [Using Cryptography to store credentials](http://android-developers.blogspot.ca/2013/02/using-cryptography-to-store-credentials.html)