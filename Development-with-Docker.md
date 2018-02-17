Developing with Docker is just as comfortable as rbenv or rvm and the typical `rails s` and `binding.pry` or `byebug` workflow, and I find it more comfortable than foreman.

After getting the docker machines and services running with `docker-compose up`, you can attach to an individual service with:
```
docker attach limestone_{service}_1`
```
where `{service}` could be `website`. This will follow the server output and using pry or byebug will be interactive. You could also run `docker attach limestone_sidekiq_1` to attach to the background processor.


***

To run rails/rake (same thing now) or bundler, you can use
```
docker-compose exec {service} rails ...`
```
For example, `docker-compose exec website rails routes` or `docker-compose exec website bundle update rails`.