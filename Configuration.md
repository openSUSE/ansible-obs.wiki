## Configuration

### Set up credentials for GitHub and RocketChat

`ansible-obs` uses environment variables to load user specific information and credentials. In order to detect if deployments are currently locked or not we need to provide some data related to the GitHub Deployments API. After a deployment got executed `ansible-obs` will notify you in Rocket Chat about it. Therefore you also need to provide the corresponding Rocket Chat webhook data. We are loading the environment
variables using the `dotenv` gem.  

Just rename the template file in the root folder of the project...

    cp .env.template .env
    vi .env

... and fill out the corresponding fields:

`GITHUB_TOKEN` should be a [GitHub's Personal Access Token](https://github.com/settings/tokens) with the `repo:status` and `repo_deployment` scopes selected.

