# Overview

AccountManager is able to encipher data using persistent symmetric or asymmetric keys, or specified secrets. By design, these keys are stored in the database. In addition, a convenience utility is provided to manipulate key stores for filesystem-based key persistence.  The Vault Service provides a mechanism to protect those keys and/or that data with a key stored outside of the database, and which is protected with a secondary secret.  Data protected by the vault service is recoverable when the database and the filesystems where the vault and and secret are stored are accessible.

Once a vault is created, it may be be used by the owner or shared (sharing a vault does not authorize access to the protected data), and can be used easily to further protect data at minimal impact to end user experience.

At present, vaults can only be created and updated using AccountManagerConsole due necessary file system operations outside the context of the web application.

