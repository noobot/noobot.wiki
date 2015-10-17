# Getting Started With Noobot

This page should help you get started with your new Noobot.

## Get Noobot up and running quickly

1. Clone the repository: `git clone https://github.com/Workshop2/noobot.git`
2. Go to `src/Noobot.Runner/Configuration` and create a copy of `config.default.json`. 
3. Rename the copy to `config.json`.
4. Go to your Team's Slack [bot integration page](https://my.slack.com/services/new/bot).
5. Enter 'noobot' as the Username and click the 'Add Bot Integration' button.
6. Copy the generated API key and paste it as your `slack` `apiToken` in `config.json`:

  ```
    "slack": {
      "apiToken": "xxxx-00000000000-xxxxxxxxxxxxxxxxxxxxxxxx"
    }    
  ```

7. Build and run your Noobot solution.

You should now be able to send messages to Noobot in your Team's Slack. Try direct messaging with `@noobot: help` to see a list of commands.