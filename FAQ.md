# Frequently Asked Questions

## I get a "Permission Denied" error when trying to import my ssh-key, why?

SSH keys are usually created with permissions set to `600` , meaning that only the creator of this key has the right to read from it. The application needs a read access, at least
temporarily, make the permissions to `644` , import the key, then set them back to `600` .

## I get the error *No encrypted data with known secret key found in stream*

In OpenKeyChain **(under the left drawer) Apps > Password Store > Accounts > (select the account) > Account key** select the key used to encrypt your passwords.

## OpenKeyChain's password prompt doesn't show up when I tap on my passwords

Be sure to disable battery optimisation for OpenKeychain in your device's settings and make sure there is no task killer running.

## Is my repository safe as a public repo

Every password in your repository is stored in an encrypted fashion and is secure as long as your GPG key's secret part is safe.

## How can I store the repository in a cloud server

Any app that provides the ability to sync folders from your device storage or SD card to the cloud can be paired with Password Store to make it happen. [Syncthing](https://syncthing.net/) is popular among Password Store users for this purpose. Once you have the passwords in a directory on your device, choose the "Use local directory" option during first run and use the "SD-Card" option to navigate to and select your passwords directory.

## I can't access my GitHub repository with my password

If you have 2 factor authentication enabled, your password is not sufficient anymore to authenticate to your repositories. You will need to generate a Personal Access Token and use that as a password in the app. Instructions for that can be found [here](https://help.github.com/en/github/authenticating-to-github/creating-a-personal-access-token-for-the-command-line)
