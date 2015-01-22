To run Angelo apps on [Heroku](https://heroku.com):

Procfile:

```
web: bundle exec ruby your_angelo_app.rb
```

in your app's Angelo::Base descendent:

```ruby
addr '0.0.0.0'
port ENV['PORT'] if ENV['PORT']
```