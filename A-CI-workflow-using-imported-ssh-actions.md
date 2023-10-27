Here's an example `.github/workflows/ci.yml` file I've used to deploy a dockerised flask application to DigitalOcean:

```yaml
name: deploy to digitalOcean
run-name: Deploy to DigitalOcean by @${{ github.actor }}
on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
       - name: Deploy Flask app
         uses: appleboy/ssh-action@v0.1.2
         with:
           host: ${{secrets.SSH_HOST}} # IP address of the server you wish to ssh into
           key: ${{secrets.SSH_KEY}} # Private or public key of the server
           username: ${{ secrets.SSH_USERNAME }} # User of the server you want to ssh into
           script: |
             cd language-APIs/nic/flask/
             git pull
             docker compose up --build -d
             echo 'Deployment successful to digital ocean'
```

This workflow is actioned on pushing the `main` branch. 

It uses an imported workflow called `ssh-action` by one `appleboy`. [Here's](https://medium.com/swlh/how-to-deploy-your-application-to-digital-ocean-using-github-actions-and-save-up-on-ci-cd-costs-74b7315facc2) a guide from the developer of that workflow that describes which hostname, username and ssh key variables you need to store in github's secrets section and how.

In order to do the ssh part manually, we could have a stage before deployment that imports and installs the ssh key to the runner so that the next stage can use ssh commands directly. However this is convenient and fine for now.

The action itself connects to the droplet, pulls the latest changes from github, and deploys the new changes using `docker compose`. The `--build` flag makes sure we don't use the cache because that means we wouldn't actually build our changes.

TODO: The script above doesn't fail gracefully. Errors don't propagate properly up to the runner's exit codes so it's not always clear that a run has failed. Figure out how the runner detects errors and then make sure that the script detects those errors and propagates them properly.
