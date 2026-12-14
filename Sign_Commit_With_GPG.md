# Setting Up GPG to Sign Git Commits on Ubuntu

This guide shows how to create a GPG key, configure Git to sign commits with it, and add the public key to GitHub. A signature lets GitHub verify that a commit was signed by a key associated with your account.

## Prerequisites

Install GnuPG:

```bash
sudo apt-get update
sudo apt-get install gnupg
```

Before generating a key for GitHub, verify the email address you plan to use with your GitHub account. The email in the commit's **committer identity** must match an email address in your GPG key that is verified on GitHub. You can use your GitHub-provided `noreply` address if you want to keep your email private.

## 1. Generate a GPG key

Run:

```bash
gpg --full-generate-key
```

Follow the prompts. Choose a key type that supports signing (RSA is a widely compatible choice; GitHub also supports other OpenPGP algorithms), set an expiration period that suits your needs, and use the verified GitHub email address in the user ID. Protect the private key with a strong passphrase.

## 2. Find the key ID

List your secret keys:

```bash
gpg --list-secret-keys --keyid-format=long
```

The output will look similar to:

```text
sec   rsa4096/3AA5C34371567BD2 2024-08-10 [SC]
uid                 Your Name <your.email@example.com>
ssb   rsa4096/4BB6D45482678BE3 2024-08-10 [S]
```

Use the long ID after the slash on the `sec` line (here, `3AA5C34371567BD2`). If you use a separate signing subkey, use that subkey's long ID instead. Keep your private key secret; only export and upload the public key in step 4.

## 3. Configure Git

Tell Git which key to use, replacing the example ID with yours:

```bash
git config --global user.signingkey 3AA5C34371567BD2
```

To sign every commit by default:

```bash
git config --global commit.gpgSign true
```

Check that your Git committer email matches an email address on your GPG key and is verified on GitHub:

```bash
git config --global user.email
gpg --list-keys --keyid-format=long
```

If needed, set the email Git uses for commits:

```bash
git config --global user.email "your.email@example.com"
```

## 4. Add the public key to GitHub

Print the public key in ASCII-armored format:

```bash
gpg --armor --export 3AA5C34371567BD2
```

Copy the complete output, including the `BEGIN PGP PUBLIC KEY BLOCK` and `END PGP PUBLIC KEY BLOCK` lines. In GitHub, open **Settings → SSH and GPG keys → New GPG key**, paste the public key, give it a title, and add it. Never upload or share your private key.

## 5. Check a signed commit

Create a commit as usual; Git will sign it if automatic signing is enabled. To inspect the most recent commit's signature locally, run:

```bash
git log -1 --show-signature
```

After pushing, GitHub should show **Verified** on the commit when its signing key and committer email meet GitHub's verification requirements.

For current details, see GitHub's documentation on [generating a GPG key](https://docs.github.com/en/authentication/managing-commit-signature-verification/generating-a-new-gpg-key), [telling Git about your signing key](https://docs.github.com/en/authentication/managing-commit-signature-verification/telling-git-about-your-signing-key), and [adding a GPG key to your account](https://docs.github.com/en/authentication/managing-commit-signature-verification/adding-a-gpg-key-to-your-github-account).
