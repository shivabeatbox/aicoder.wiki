Setup Documentation

1. Install the app on your Jira Cloud site
2. Configure GitHub repo settings in Project Settings > Agile AI
3. Add this workflow file to your repo 
https://github.com/shivabeatbox/aicoder/blob/2fc8e693b366b2601dd7a9c146db3cf177609a20/.github/workflows/main.yml
4. Install Claude on github
5. Setup the secrets
#   ANTHROPIC_API_KEY  - Your Anthropic API key (https://console.anthropic.com)
#   GIT_TOKEN          - GitHub PAT with repo + PR permissions
#   FORGE_WEBHOOK_URL  - Your Forge web trigger URL that is generated in your app settings under space settings of your project
6. You will see the button under ticket summary of any ticket which near the + icon in app actions