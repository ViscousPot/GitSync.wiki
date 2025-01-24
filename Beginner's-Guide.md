
> [!important]
> **Prerequisites:** 
> <br />- Visit the [GitHub signup page](https://github.com/signup) and create an account!

## Creating a private repository

> [!note]
> If you already have an existing repository synced from another location, you can skip this step.

[what is a repository?](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories)

We will be creating a new private repository on GitHub to hold the files you want to sync. While this offers a secure and private solution, keep in mind that no system is completely immune to determined attackers.

1. Log into your GitHub account.
2. Click your profile icon in the top right.

![Profile icon on github.com](https://github.com/user-attachments/assets/5b394787-4773-4aa3-8068-41a514dfe826)

3. Select "Repositories" from the sidebar.

!["Repositories" in sidebar](https://github.com/user-attachments/assets/389e683a-6101-4f76-98a3-43cd6950f51a)

4. Click "New" to create a new repository.

![New repository button on github.com](https://github.com/user-attachments/assets/0eb2b93a-a4d7-4b5a-b37f-cb97ca38ede0)

5. Enter the repository details:
    - Name (required)
    - Description (optional)
    - No need to initialize with a README, add a .gitignore, or select a license.
6. Click "Create repository".

![Screen Shot 2025-01-20 at 19 45 14](https://github.com/user-attachments/assets/8bbb363a-3908-4682-b676-4c480557cacb)

#### You’re all set!


## Next steps

GitSync will guide you through the setup process when you install it, for the most part. However, here are detailed instructions for key steps you need to have completed:

1. Authenticate with the default GitHub oAuth option ([or any other provided auth option](https://github.com/ViscousPot/GitSync/wiki/Authentication-Methods))
2. Select the repo you created in the previous step from the "Clone remote repository" list
3. Select a (or create a new) **empty** local directory to hold the files to be synced and wait for the initial clone to complete
4. **(optional)** Copy any initial contents you want to start with into the directory from the previous step
5. **(optional)** Turn on auto sync when a particular app is opened or closed on the device ([or use one of the many other sync options provided](https://github.com/ViscousPot/GitSync/wiki/Sync-Mechanisms#manual-sync))
