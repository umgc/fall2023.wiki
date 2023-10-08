This page will describe how to download, install, and use Sourcetree to manage source code status and interface with the Git repositories hosted in GitHub.

# Sourcetree Setup and Configuration

## Download Sourcetree
Navigate to this website and download the Sourcetree application for your specific development environment: https://www.sourcetreeapp.com/. 

<img width="1199" alt="Screenshot 2023-10-07 at 1 53 57 PM" src="https://github.com/umgc/fall2023/assets/8810545/2d9a1e48-7872-4a24-b48d-cd867c04247a">

This site will provide a high-level overview of how to interact with Sourcetree and what it is used for. The following sections will outline how to setup Sourcetree locally to interact with the Git repository setup by the university.

## Generate SSH Keys

The Git repository setup by UMGC does not support pushing with username and password authentication. Before setting up your account in Sourcetree, you will have to create an SSH public/private key pair (assuming you don't have one already).
On Windows, follow the instructions in this article for creating a new SSH key pair: https://www.howtogeek.com/762863/how-to-generate-ssh-keys-in-windows-10-and-windows-11/.
If you are on Mac/Linux systems, use the instructions in this article: https://docs.tritondatacenter.com/public-cloud/getting-started/ssh-keys/generating-an-ssh-key-manually/manually-generating-your-ssh-key-in-mac-os-x.

## Upload SSH Keys to GitHub

After generating new SSH keys, you will have to upload the SSH public key to GitHub to associate it to your account. Follow the steps in the screenshots to associate the public key to your account, or follow the instructions in this article: https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account.

1. Log into GitHub and click on your account icon

<img width="1726" alt="SSH 1" src="https://github.com/umgc/fall2023/assets/8810545/acbcba9e-ac3f-45b3-9464-13f2879abf00">

2. Click on the "Settings" icon

<img width="318" alt="SSH 2" src="https://github.com/umgc/fall2023/assets/8810545/510cfe95-ae9b-4dec-94dc-8d9cec1898f2">

3. Click the "SSH and GPG Keys" tab

<img width="1726" alt="SSH 3" src="https://github.com/umgc/fall2023/assets/8810545/2b37d144-a71c-4769-a2e4-a42d433c0069">

4. Print your SSH key so you can copy it

<img width="1726" alt="SSH 4" src="https://github.com/umgc/fall2023/assets/8810545/c12da03d-e668-45c1-8173-44c3924d12ca">

5. Fill in the title with the cert common name (my cert common name is "zacharycapella@C02YM0JPJGH7.local")

<img width="1726" alt="SSH 5" src="https://github.com/umgc/fall2023/assets/8810545/62a96e36-cbea-40a3-8f60-3b714672909f">

6. Fill in the key content

<img width="1726" alt="SSH 6" src="https://github.com/umgc/fall2023/assets/8810545/0e11e12e-3165-451c-8a0a-9ed12798fb91">

## Setup Account in Sourcetree

Open the Sourcetree application, and click the settings. On a Mac, you would open the Sourcetree application and then select Sourcetree -> Settings. It should look something like the screen below:

<img width="855" alt="Sourcetree Settings" src="https://github.com/umgc/fall2023/assets/8810545/e50cf783-4766-4c17-b885-fc6e9380fcc6">

Open the Accounts tab, highlighted above. 

## Clone Repository
## Add Repository to Sourcetree

# Configuration Management

## Branching Structure

![Branching Structure](https://github.com/umgc/fall2023/assets/8810545/e7987f7c-1c27-42b3-90b9-f7af1b2edb88)
