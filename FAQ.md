# Frequently Asked Questions

## I get a "Permission Denied" error when trying to import my ssh-key, why?

SSH keys are usually created with permissions set to `600` , meaning that only the creator of this key has the right to read from it. The application needs a read access, at least
temporarily, make the permissions to `644` , import the key, then set them back to `600` .

## I get the error *No encrypted data with known secret key found in stream*

In OpenKeyChain **(under the left drawer) Apps > Password Store > Accounts > (select the account) > Account key** select the key used to encrypt your passwords.

## OpenKeyChain's password prompt doesn't show up when I tap on my passwords

Be sure to disable battery optimisation for OpenKeychain in your device's settings and make sure there is no task killer running.
