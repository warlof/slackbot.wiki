![Documentation Version](https://img.shields.io/badge/version-0.7.x-blue.svg)

# Slack side
> Since the bot is using a non public endpoint, we're not able to use the application process which is using OAuth.
> That why we need to use test-token which is giving few more power than OAuth

1. go on [Slack Test Tokens](https://api.slack.com/docs/oauth-test-tokens)
2. click on `Create token` just near the team to which you want to link your SeAT (keep it near you, we will need it later)

# Server side

## SeAT
> First of all, ensure you're using the latest composer and SeAT version.
> We assume you will run all command with the `SeAT user`. This is mandatory.

1. put your SeAT instance offline by running `php artisan down`
2. including slackbot into SeAT with `composer require warlof/slackbot`
3. add the plugin to your SeAT instance by editing the file in `config/app.php` and append this line `Seat\Slackbot\SlackbotServiceProvider::class` after `// Example\Package\ServiceProvider::class`
4. publish the newly installed package with `php artisan vendor:publish --force`
5. update your database with `php artisan migrate`
6. back your SeAT instance online with `php artisan up`
7. sign to your instance with a superuser and go into `Slackbot > Slackbot Settings` in order to setup the plugin

## Setting up
1. First of all, you need to setup the Slack Token into `Slackbot > Slackbot Settings`, fill the token field and hit `update` button
2. Click both on `Update Slack channels and groups` and `Update Slack users`
3. Edit your slack permission going on `Slackbot > Slack Access Management`

## Supervisor
> In this part, we assume your part of either `sudo` or a `root` user

In order to keep slack data up to date (like channels and users), you need to run the RTM daemon `slack:daemon:run`. Since you probably don't want to keep an eye on every thing the daemon is doing, we will defeer it's control to `supervisor` which is already handling SeAT job.

- create a new supervisor configuration file or edit the seat supervisor file (by default, it is located into `/etc/supervisor/conf.d/seat.conf`)
- append the following lines
```
[program:seat-slackbot]
command=/usr/bin/php **/var/www/seat/artisan** slack:daemon:run
process_name = %(program_name)s-80%(process_num)02d
stdout_logfile = /var/log/seat-80%(process_num)02d.log
stdout_logfile_maxbytes=100MB
stdout_logfile_backups=10
numprocs=1
directory=**/var/www/seat**
stopwaitsecs=600
user=**SEATUSER**
```

Replace the following thing according to your SeAT configuration :
- `command`
- `directory`
- `user`

Finally, restart supervisor with `service supervisor restart`

## Scheduler
When everything is correctly setup, go on your SeAT instance on `Configuration > Schedule` and ensure that `slack:update` is in the list. If not, you can add it with `every five minutes` rule.

# Disclaimer
> If you're installing slackbot on an existing and used SeAT and/or Slack Team, you should ask to all your member to ensure they have exactly the same mail address on both platform.

> In other case, they will encounter issue due to an miss syncing stage between Slack and SeAT.