## Debugging
Developing with Docker is just as comfortable as rbenv or rvm and the typical `rails s` and `binding.pry` or `byebug` workflow, and I find it more comfortable than foreman.

After getting the docker machines and services running with `docker-compose up`, you can attach to an individual service with:
```
docker attach limestone_{service}_1`
```
where `{service}` could be `web`. This will follow the server output and using pry or byebug will be interactive. You could also run `docker attach limestone_sidekiq_1` to attach to the background processor.


***
## Commands
To run rails/rake (same thing now) or bundler, you can use
```
docker-compose exec {service} rails ...`
```
For example, `docker-compose exec website rails routes` or `docker-compose exec web rails c`.

### Bundler

Just running `docker-compose exec website bundle` will put the machine's Gemfile.lock in a bad state when restarting. The image will also need to be rebuilt with `docker-compose up --build`. It won't take as long as it did the first time because of cached Docker layers.

***

## Stopping Services
To stop services, ctrl+c from the terminal you wrote `docker-compose up` from will send the terminate signal to all running processes. There's a bug in Docker where sometimes it will instead output `ERROR: Aborting`. In this event, running `docker-compose down` will kill the still running processes.

To start your environment over, you can delete all volumes while shutting down with `docker-compose down -v`. This will delete your database and return your disk to its original state. All uploads in the `storage` folder would be removed.

## ENV Variables
I use the [Jet CLI](https://documentation.codeship.com/pro/jet-cli/installation/) to encrypt the .env file. First time setup goes like this:
1. Install the Jet CLI. On Mac you can do that with `brew cask install jet`.
2. `jet generate` will make your codeship.aes file.
3. Customize and rename your `.env-example` file as `.env`.
4. `jet encrypt .env .env.encrypted` will encrypt your .env file and save the result to .env.encrypted. You can keep this file in your source control safely.
5. **Remember to keep your .aes files and .env out of source control**. If you accidentally commit and push them, reroll all keys and secrets within, and remove any sensitive files. Even if the repo is private.

With the .env.encrypted file in place you're now able to hook up codeship testing to your repo - codeship-services and codeship-steps.yml are already in place. You can run a local version of these tests with `jet steps`. This replicates the full cloud test environment locally 👍.

## Learning More

If you want to know more about how Docker works (it's pretty neat), I recommend the [Dive into Docker](https://diveintodocker.com/) course by Nick Janetakis.