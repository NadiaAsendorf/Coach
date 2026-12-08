# Heroku: how to start the app. Background jobs (plan saving, streaming answers) run inside Puma
# when SOLID_QUEUE_IN_PUMA is set (see config/puma.rb), so one web dyno is enough.
web: bundle exec puma -C config/puma.rb
# Runs on every deploy, before the new version starts
release: bin/rails db:migrate
