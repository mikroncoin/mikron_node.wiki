Account Comment, a.k.a. Public Label, is a new feature in Mikron.

Owners can attach a short, descriptive label to their accounts, and these are stored in the account block chain, and visible to everyone.  

**Use cases**.  Account labels are useful for oft-used accounts.  A label on an account from where payment is done to many partners is useful, as reciepients will immediately see the descriptive label of the account.  Similarly, a label on an account where payment is expected is useful, so that payers can more easily find and identify the payment account.
Although comments can be overwritten, it is not recommended to use a high number of account comments on a single account (e.g. changing the account comment before each transaction -- this is certainly not recommended).

**Visibility, privacy**.  Due to their visibility, account comments should be used with care, should not include privacy-sensitive information. 

**Details**.  Comments can be overwritten by newer comments on the same account, always the most recent one is valid, but historical ones are also preserved in the block chain.  Comment text can include UTF8 encoded characters, and  can be up to 160 bytes in length (corresponding to 160 characters, or less if special (multi-byte) characters are used).  Account comment can be attached only to existing account chains, that is, on account that already have balance (have at least one open block).

**Technical**.  Internally account comments are stored in their own block, of the newly introduced type 'comment'.  Comment text is stored in a variable-length field, to save space (most comments are less than 160 bytes) -- this is a novelty in Mikron.  Account comments were introduced with [[Epoch2]] (a non-compatible network update, switched on Aug 12, 2019).