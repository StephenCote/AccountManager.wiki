# Overview

AccountManager is able to encipher data using persistent symmetric or asymmetric keys, or specified secrets. By design, these keys are stored in the database. In addition, a convenience utility is provided to manipulate key stores for filesystem-based key persistence.  The Vault Service provides a mechanism to protect those keys and/or that data with a key stored outside of the database, and which is protected with a secondary secret.  Data protected by the vault service is recoverable when the database and the filesystems where the vault and and secret are stored are accessible.

Once a vault is created, it may be be used by the owner or shared (sharing a vault does not authorize access to the protected data), and can be used easily to further protect data at minimal impact to end user experience.

At present, vaults can only be created and updated using AccountManagerConsole due necessary file system operations outside the context of the web application.

# Creating a Vault

Vaults are associated with a specific AccountManager user, are given a name that is unique to that user, and associated with two different file system paths.  The first path is the location of the vault keys.  The second path is the location of the encrypted credential used to decrypt the vault key.  

The following command is used to create a new vault:

`java -jar AccountManagerConsole.jar -organization /FirstContact -username test@foo.bar -password password -vault -action create -name triage -path /path/to/vault -credential /path/to/credential/triage.credential.json`

There is no restriction to the number of vaults that can be created, but the name must be unique with respect to the owner.

The following artifacts are created for each vault:

* A DataType object named for the vault, located in a group named .vault under the owner's logical home directory
   * This data includes the public vault key, and enciphered references to the private vault and credential key locations on the file system.
* A GroupType object named for the vault, located below the .vault group.
* Zero or more DataType objects below the named vault group, each representing a rotating cipher associated with the vault.  Each instantiation of the VaultService, or on demand, or after a configurable number of operations, will cycle a new symmetric cipher.
* The vault key, located on the file system, is the enciphered private key.
* The credential file, located on the file system, is the enciphered secret used to access the vault key.

# Listing Vaults

Vaults can be listed by viewing the data of a particular user's vault directory, assuming the requester has access.   In particular, the _urn_ reference is primarily used for internal vault references. The following example demonstrates how to list the vault from the console.

`java -jar AccountManagerConsole.jar -organization /FirstContact -username test@foo.bar -password password -vault -action`

The result is: `triage (am:data:firstcontact:data:home.testfoo.bar..vault:dhjpywdl)` where the _urn_ is in the parenthesis.

From the example UI, the same information can be discovered by finding the group, and then listing the data in the group.

> /// Find the vault group
> var oVaultGroup = AM6Client.find("GROUP","DATA","/Home/test@foo.bar/.vault");

> /// Fetch the first 10 results
> var aVaultList = AM6Client.list("DATA",oVaultGroup.objectId,0,10);

