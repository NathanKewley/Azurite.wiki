In this post we will look at how to deploy to Azure using GitHub actions and azurite. This is based off the [azurite-sample-project](https://github.com/NathanKewley/azurite-sample-project)

## GitHub Project Setup

There are a few things we need to configure in the GitHub project to allow authentication into Azure.

### Create Azure AD Application Registration

For authentication into Azure we will be using a `Service Principal` via an Azure AD App Registration. This allows us to have a specific identity and associated permissions assigned to the GitHub Project. To create an Azure AD App Registration:

* Go to the `Subscriptions` service and take note of the `Subscription ID` for your primary subscription
* Browse to `App registrations` in the `Azure Active Directory` service and select `New registration`
* Set the name to something like `GitHubActions`
* Leave the `Supported account types` as the default `Single tenant` option
* We can ignore the `Redirect URI`
* Hit `Register` to create the App Registration

Once you have registered the application there will be a few values to take note of from the App Registration Overview: 

* Application (client) ID: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
* Directory (tenant) ID: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx

You will then need to go to `Certificates & secrets` section of your app registration and create a new client secret. Take note of this value also.

### Configure GitHub Secrets

Once you have the required values the next step is to add them to the secret store in your GitHub project. You will need to format your credentials as a block of JSON:

```
{
  "clientId": "<GUID>",
  "clientSecret": "<GUID>",
  "subscriptionId": "<GUID>",
  "tenantId": "<GUID>"
}
```

This block of JSON will be added as a single secret: `AZURE_CREDENTIALS`

You will also need to add the Subscription ID as a separate credential as well

![](/images/github_blog_secrets.png)

### Assign Permissions to Azure Ad App Registration
Lastly you will need to assign appropriate permissions to the Azure App Registration. Do this from the Azure portal for each subscription you will be deploying into:
* Select `Subscription` -> `IAM` -> `Role Assignments`
* `Add` -> `Add Role Assignment`

Note that you will need to search specifically for the name of your App Registration as they are not shown in the list by default. 

In this instance I have given `Contributor` access each subscription. In most cases this is what you will want to do.


## Setting up the project

As with all azurite projects we need a `configuration` and `bicep` folder. If you are not familiar with this I suggest you check out the [orchestrate-azure-bicep-deploys-with-azurite](https://nathan.kewley.me/2021-04-20-orchestrate-azure-bicep-deploys-with-azurite/) post. 

For this instance lets say we have a small project just like the [azurite-sample-project](https://github.com/NathanKewley/azurite-sample-project), which is structured like the following:
```
azurite-sample-project
├── README.md
├── bicep
│   ├── automation
│   │   └── automation_account.bicep
│   └── storage_account.bicep
├── configuration
│   ├── Sandbox
│   │   ├── rg-azurite-test-01
│   │   │   ├── dummy_storage.yaml
│   │   │   └── location.yaml
│   │   └── rg-azurite-test-02
│   │       ├── dummy_storage.yaml
│   │       └── location.yaml
│   └── azurite-test
│       ├── rg-azurite-test-01
│       │   ├── location.yaml
│       │   ├── azurite_automation_account.yaml
│       │   └── azurite_automation_storage.yaml
│       └── rg-azurite-test-02
│           ├── dummy_storage.yaml
│           └── location.yaml
├── requirements.txt
└── scripts
    └── SlackNotify.py
```

From this structure we can see the project is deployed across multiple subscriptions:

* Sandbox
* azurite-test

## Deploying with a GitHub Action

Create `deploy.yml` in `./github/workflows` that looks like the following:

```
name: azurite deploy-account

on:
  push:
    branches:
      - master

jobs:
  deploy:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: [3.8.5]

    steps:
    - uses: actions/checkout@v2

    - uses: azure/login@v1
      with:
        creds: ${{ secrets.AZURE_CREDENTIALS }}

    - name: Set up Python ${{ matrix.python-version }}
      uses: actions/setup-python@v2
      with:
        python-version: ${{ matrix.python-version }}

    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        if [ -f requirements.txt ]; then pip install -r requirements.txt; fi

    # This will need to be built from source as per the main project readme.md for now not pip package is published
    - name: Install azurite
      run: |
        pip install azurite

    - name: Deploy
      run: |
        azurite deploy-account
```

This workflow will run when code is pushed to the `master` branch. When run it will use the credentials we setup earlier to authenticate to Azure before setting up python and installing azurite. Once azurite is installed it will then run `azurite deploy-account`, this will deploy the entire project across all subscritpions. 

Worth noting here you could have an action that runs on a push to a `dev` branch that rune `azurite deploy-subscription <dev-subscription>` along with the push to master running `azurite deploy-subscription <prod-subscription>`. This would give you control over promotion of new code between environments.

Thats it, your azurite project will now deploy out to Azure when you push the code updates to GitHub. This is of course a super minimal example and could be expanded on in every direction. 