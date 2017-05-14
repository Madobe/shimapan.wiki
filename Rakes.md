## Shimapan

### `rake shimapan:run`

This starts up the bot including setting up the database connection and settling some inherited class variables. It can take a deployment environment as an additional parameter (eg. `rake shimapan:run:production`). The default environment is `development`. `test` is not a valid run environment for obvious reasons.

### `rake shimapan:restart`

This is supposed to restart the bot. It does restart the bot but it also has a chance to collide and fail because both the operations are done concurrently so the first bot can end up deleting the second bot's PID file and causing Hell to break loose. Easily fixed but I haven't done it yet.

### `rake shimapan:stop`

Kills off Shimapan based on the PID file located at `/var/run/shimapan/shimapan.pid`. The directory the PID file is located in must be created as a superuser and then `chown`d to the user you are going to run the bot on. You have to manually kill the bot if this isn't done.

## Console

### `rake console`

Opens an irb shell with all the bot's managers, models, utilities, etc. already loaded in and ready for use. Use `ENV=production rake console` for example to change the environment this shell runs in. Default is development.

## Tests

### `rake test`

Also known as `rake test:regular`. Just runs every single test in the spec folder. If you want to run specific tests, each one needs to also run with `setup_test.rb` included because that's what sets up the connections.

## Migrations

For migrations, you're better off searching the Ruby on Rails documentation. This project utilizes the [active_record_migrations gem](https://github.com/rosenfeld/active_record_migrations) which just wraps the Rails tasks.