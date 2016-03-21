Concepts and implementation details for proving validity for a data item.

## General workflow description
A user wants his data to be validated. He choses a data item, and signs it. The signature is then saved within the system, and everyone could verify the existence.

## Concepts
Targeted questions:
 * What is supposed to be signed? Data, Meta data or both?
 * Where does the key come from? Locally stored or from a key store?
 * What kind of encryption is used? A fully qualified signature?
 * Is verifying a signature needed?
 * Needs the DataFinder to support an automatic signature, when importing a data item? (Keystore concept)

### Key management
Extracting from local file or keystore for the key?
 * depending on the other implementation of auth wizard, and grid authentification
 * first implementation, a file is chosen, a password is asked for and then the private key is used (see putty pageants workflow, when loading a key)

### Signing strategy
Common [RSA - German](http://de.wikipedia.org/wiki/RSA-Kryptosystem) and [RSA - English](http://en.wikipedia.org/wiki/RSA)
 * "textbook" RSA - insecure
 * Hash RSA (Hash of the message), then signature: securer (explained in "Introduction in modern cryptography" by Jonathan Katz and Yehuda Lindell on page 426 pp
  * Hash function needs to be collision resistent

Qualified?! : using certificates or smartcards?!

### Data only
Signature process
 * Take the data stream from an object 
 * Hash it
 * Sign Hash
 * Store signature in Meta Data in the specific property
 * Store information on signer in specific property of the meta data

Verification process:
 * Take the public key of the signee
 * Extract the Hash of the message trough the signature
 * Compare Hashed message and calculated Hash

### Meta Data only
[Using XML - Signatures](http://en.wikipedia.org/wiki/XML_Signature)

Signature Process
 * get all meta data for the object
 * build an xml file representing the meta data (maybe in [dublin core](http://en.wikipedia.org/wiki/Dublin_Core] format) and as canonical xml file
 * sign the xml file with a xml signature (detached)
 * store the xml file with the signature, into the same location of the data object.

Verification Process 
 * get the meta data of the object
 * build the corresponding xml file
 * verify the built xml file with the signature stored on the server


### Data and Meta data
NOT SECURE?! Needs to be thought over and verified
 * Take the data stream from an object
 * Take the meta data of the object (not the specific signing properties)
 * !!!Append the meta data stream to the data stream!!!
 * Hash it
 * Sign the Hash
 * Store signature in Meta Data in the specific property
 * Store information on signer in specific property of the meta data

Verification process:
(needs to use the same hashing function as in the signing process)
 * Take the public key of the signee
 * Extract the Hash of the message trough the signature
 * Take the meta data of the object (not the specific signing properties)... see above
 * Compare Hash message and calculated Hash

Problems:
 * can not ensure that the item and the message were not changed? --> having a different modification date is that sufficient?
 * How to connect the meta data and the data item?


Better solution: separate signature for data and meta data!

## Implementation  Details
As a script extension that can be loaded.

Property for
 * Signature: "____signature_____" : integer
 * Public key: "____pubKey____" : integer
 * Signee:"____signee____" : 
  * "____first name____": String
  * "____Lastname____": String
  * "____organisation____": String

### Python librarys
Some links:
 * [Cryptography and Python - workshop paper](http://www.python.org/workshops/1995-05/pct.html)
 * [PyCrypto Toolktit -- python library](http://www.dlitz.net/software/pycrypto/)
 * [cryptopy -- python library](http://pypi.python.org/pypi/cryptopy/1.O)
 * [keyCzar](http://www.keyczar.org/) -- open source cryptographic toolkit, initiated by the Google Security Team
 * [M2Crypto](http://sandbox.rulemaker.net/ngps/m2/) -- OpenSSL wrapper for Python, crypto toolkit for Python, using SWIG to tie to native libraries
 * [pyGlobus](http://acs.lbl.gov/projects/gtg/projects/pyGlobus/) -- binding of GT to Python using SWIG (can also create proxy certificates, like [here](http://dev.globus.org/wiki/Security/ProxyCertTypes#Using_Python_to_Generate_a_Proxy_Certificate))
 * [pyxmlsec](http://pyxmlsec.labs.libre-entreprise.org/index.php?section=home) python library to sign xml documents
 * [pyxmldsig](http://www.decalage.info/python/pyxmldsig)Easier interface to the pxymlsec library (maybe not as functional)

### Script workflow
Easy implementation as script extension
 * chose a data item
 * right click on data item and chose the script: Sign data
 * a window pops open - asking for the key location and encryption mode (qualified/ not qualified?)
 * hash is generated
 * hash is signed with the corresponding key and encryption
 * signed hash is stored in the repository

### Programming development
Test driven Pair Programming:
 * Person A: Driver Role --> writes test
 * Person B: Observer
 * Switch roles
 * Person B: Driver Role --> implements feature
 * Person A: Observer
 * Switch roles
 * Person A: Driver Role --> writes test
 * ...

## Pending
 * Decision on library 
 * Decision on implementing "Meta Data and Data" signing strategy 
 * Decision on qualified signature (and its possibilities)
