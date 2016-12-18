![Documentation Version](https://img.shields.io/badge/version-2.x.y-blue.svg)

# Requirements
In order to be used, Slack is requiring https url on its new Event API. It doesn't allow unstrusted SSL certificate (auto generated one). You can claim free certificates from Let's Encrypt or Start SSL.

# Slack side

1. go on [Slack Application](https://api.slack.com/apps)
2. clic on `Create New App`
3. on left side, clic on `OAuth & Permissions` and put `https://domain/slackbot/oauth/callback` and save changes.
4. on left side, clic on `Event Subscriptions` and put `https://domain/slackbot/event/callback` (wait for check)
5. into `Team Events` section, add following event :
 - channel_archive
 - channel_created
 - channel_deleted
 - channel_rename
 - channel_unarchive
 - group_archive
 - group_close
 - group_open
 - group_rename
 - group_unarchive
 - message.channels (used in order to track channel join or leave events)
 - message.groups (used in order to track group join or leave events)
6. hit `Save Changes` at the bottom
7. on left side, go on `Basic Information` and be ready to fill SeAT settings on next steps.

# Server side

## SeAT
> First of all, ensure you're using the latest composer and SeAT version.
> We assume you will run all command with the `SeAT user`. This is mandatory.

1. put your SeAT instance offline by running `php artisan down`
2. including slackbot into SeAT with `composer require warlof/slackbot`
3. add the plugin to your SeAT instance by editing the file in `config/app.php` and append this line `Warlof\Seat\Slackbot\SlackbotServiceProvider::class` after `// Example\Package\ServiceProvider::class`
4. publish the newly installed package with `php artisan vendor:publish --force`
5. update your database with `php artisan migrate`
6. back your SeAT instance online with `php artisan up`
7. sign to your instance with a superuser and go into `Slackbot > Slackbot Settings` in order to setup the plugin

## Setting up
1. First of all, you need to setup `Slack Client ID`, `Slack Client Secret` and `Slack Verification Token` into `Slackbot > Slackbot Settings`, fill the field and hit `update` button
2. If needed, authenticate yourself using Slack Team credentials and confirm the team you want to bind with SeAT.
3. On success and back to SeAT, click both on `Update Slack channels and groups` and `Update Slack users`
4. Edit your slack permission going on `Slackbot > Slack Access Management`

## Scheduler
When everything is correctly setup, go on your SeAT instance on `Configuration > Schedule` and ensure that `slack:update` is in the list. If not, you can add it with `every five minutes` rule.

# Disclaimer
> If you're installing slackbot on an existing and used SeAT and/or Slack Team, you should ask to all your member to ensure they have exactly the same mail address on both platform.

> In other case, they will encounter issue due to an miss syncing stage between Slack and SeAT.