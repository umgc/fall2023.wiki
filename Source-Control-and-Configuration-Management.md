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

Open the Accounts tab, highlighted above. Follow the next steps to connect Sourcetree with your GitHub account.

1. Click the "Add" button to add a new account.

<img width="890" alt="Add Account" src="https://github.com/umgc/fall2023/assets/8810545/1b83000e-0109-4396-84d1-2d3a3393a90b">

2. Select GitHub from the dropdown list, add your GitHub username, select your public key, and click the "Connect Account" button.

<img width="890" alt="Connect Account" src="https://github.com/umgc/fall2023/assets/8810545/214edf4c-35c4-433b-ae1e-d146cca0f149">

3. This will open a popup in a web browser. Confirm the popup and open the application in Sourcetree.

<img width="514" alt="Open Sourcetree" src="https://github.com/umgc/fall2023/assets/8810545/67648b76-3d97-4ee1-807c-5738bc9d672a">

4. This will redirect you to the Sourcetree account creation form. Click the "Save" button to create your account.

<img width="885" alt="Save Account" src="https://github.com/umgc/fall2023/assets/8810545/a786c335-c5d5-4967-854d-3e513e9d4b2b">

If it was successful, you should see an account similar to the following picture:

<img width="885" alt="Successful Account" src="https://github.com/umgc/fall2023/assets/8810545/0ab1f813-c901-480c-be99-aa9453ca402e">

## Clone Repository

After setting up your account in GitHub to authenticate with SSH keys, and configuring Sourcetree with your GitHub account, we need to clone the repository. There are several ways to achieve this, but the command line is the simplest way. Perform the following steps from within the folder you want to store the Git repository.

**NOTE:** these steps will reference Unix-like commands. If you are using PowerShell, you will have to modify the commands to fit your environment.

```
mkdir cogniopen
git clone https://github.com/umgc/fall2023.git cogniopen/
```

If that was successful, proceed to adding the repository to Sourcetree.

## Add Repository to Sourcetree

1. Open the Sourcetree application, and click the "New" dropdown list.

<img width="476" alt="New Repository" src="https://github.com/umgc/fall2023/assets/8810545/44d3f0d4-b9bc-41da-8299-eb8bec044be8">

2. Select the option "Add Existing Local Repository"

<img width="481" alt="Add Repo" src="https://github.com/umgc/fall2023/assets/8810545/66a6c04c-876f-4476-970c-dc331db4fa83">

3. Select the folder you checked out the repository to in the previous section, and select "Open."

<img width="801" alt="Select Repo" src="https://github.com/umgc/fall2023/assets/8810545/93041d33-721f-4503-a8b2-fa6996c08e5a">

If that was successful, Sourcetree should look like the following picture:

<img width="478" alt="Repo Success" src="https://github.com/umgc/fall2023/assets/8810545/51c36014-d6d7-4456-8475-b02371c96f2b">

# Configuration Management

## Branching Structure

![Branching Structure](https://github.com/umgc/fall2023/assets/8810545/e7987f7c-1c27-42b3-90b9-f7af1b2edb88)

## Pushing Code

The following series of screenshots will demonstrate creating a feature branch, fetching that branch in Sourcetree, checking it out, making code changes, committing them, seeing those changes in GitHub, and creating a Pull Request.

1. Open GitHub and click the Branches option

<img width="1728" alt="Create Branch" src="https://github.com/umgc/fall2023/assets/8810545/bf0317ad-3ee6-4ad4-bae7-2a1df2bba44f">

2. Click the "New Branch" button

<img width="1728" alt="New Branch" src="https://github.com/umgc/fall2023/assets/8810545/cf47893d-6fd4-473d-aba4-275143215efd">

3. Create a new feature branch following the format of `feature/<new_feature>` and click "Create New Branch."

<img width="1728" alt="Create Branch Button" src="https://github.com/umgc/fall2023/assets/8810545/42712e9b-2aa4-456b-804c-d8fae830a981">

4. Open the Sourcetree application and double click on the repo.

<img width="476" alt="Sourcetree Bookmark" src="https://github.com/umgc/fall2023/assets/8810545/49ffda2b-ac93-4ed7-b27a-7251b5188d2f">

5. Click the "Fetch" button.

<img width="1048" alt="Open Sourcetree Checkout" src="https://github.com/umgc/fall2023/assets/8810545/861f1bd0-bee9-4c7d-9bba-f83dfa551f79">

6. Check the box to fetch all remotes, and click the "Ok" button.

<img width="1048" alt="Fetch" src="https://github.com/umgc/fall2023/assets/8810545/4a95affd-2d82-431c-b2f9-653b5b426012">

7. Scroll down on the left side, and find the new branch created and double click on it.

<img width="1048" alt="Checkout Branch" src="https://github.com/umgc/fall2023/assets/8810545/ae798b0a-ad4c-45e0-b6e3-00936a00d30d">

8. Click the "Checkout" button.

<img width="1048" alt="Checkout Button" src="https://github.com/umgc/fall2023/assets/8810545/8e1fc9a4-4191-4d54-8e7b-764b44621113">

9. Observe that the branch has been checked out.

<img width="1048" alt="Observe Checkout" src="https://github.com/umgc/fall2023/assets/8810545/8dda7b8c-0295-44a0-8adb-438212b51f3f">

10. Make a code change, see that code change is registered in Sourcetree, and commit the code.

<img width="1048" alt="Code Unstaged" src="https://github.com/umgc/fall2023/assets/8810545/94222656-7f0d-4172-99ea-a8f23b07d17f">

<img width="1048" alt="Staging Page" src="https://github.com/umgc/fall2023/assets/8810545/f961e101-1750-46d5-bdda-31e42ec6b390">

<img width="1048" alt="Add Commit" src="https://github.com/umgc/fall2023/assets/8810545/5795c100-c43a-43f2-9523-1b4cfc9f8e10">

11. After committing the code, you will need to push it to GitHub.

<img width="1048" alt="Prepare Push" src="https://github.com/umgc/fall2023/assets/8810545/cfc0b1ca-a491-4025-bace-5e73d1230343">

<img width="1048" alt="Push" src="https://github.com/umgc/fall2023/assets/8810545/c22e32fe-a827-4016-87ae-796f87c2aaa9">

<img width="1048" alt="Post Push" src="https://github.com/umgc/fall2023/assets/8810545/2f458460-2ffb-41cf-b56a-b6d4ffed6911">

12. Open GitHub, view the changes, and create a Pull Request.

<img width="1728" alt="GitHub Notice" src="https://github.com/umgc/fall2023/assets/8810545/bb955f16-adfa-40de-b9e7-f86046293769">

<img width="1728" alt="GitHub Diff" src="https://github.com/umgc/fall2023/assets/8810545/84b0f5f3-c3b3-4a1b-a18d-3f7ab620f0ac">

<img width="1728" alt="Open PR" src="https://github.com/umgc/fall2023/assets/8810545/152fa499-6433-4bd2-ab39-812a1b04147c">

