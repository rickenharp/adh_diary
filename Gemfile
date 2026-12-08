# frozen_string_literal: true

source "https://rubygems.org"

# gem "hanami", "~> 3.0"
# gem "hanami-cli", "~> 3.0"
# gem "hanami-assets", "~> 3.0"
# gem "hanami-action", "~> 3.0"
# gem "hanami-db", "~> 3.0"
# gem "hanami-router", "~> 3.0"
# gem "hanami-view", "~> 3.0"

gem "hanami", "~> 3.1.0.rc1"
gem "hanami-cli", "~> 3.1.0.rc1"
gem "hanami-action", "~> 3.1.0.rc1"
gem "hanami-assets", "~> 3.1.0.rc1"
gem "hanami-db", "~> 3.1.0.rc1"
gem "hanami-router", "~> 3.1.0.rc1"
gem "hanami-view", "~> 3.1.0.rc1"

gem "dry-types", "~> 1.7"
gem "dry-validation"
gem "dry-operation"
gem "puma"
gem "rake"
gem "pg"

gem "bcrypt"
gem "omniauth"
gem "omniauth-oauth2-generic"
gem "omniauth-oauth2"

gem "rodauth"
gem "mail"

gem "tilt", "~> 2.7"
gem "rubyzip", "~> 3.0"
gem "dry-effects", "~> 0.5.0"
gem "i18n", "~> 1.14"
gem "rack-unpoly", "~> 0.5.0"
gem "prawn", "~> 2.5"
gem "prawn-table", "~> 0.2.2"
gem "faraday", "~> 2.13"
gem "sentry-ruby", "~> 7.0"

gem "gruff"

gem "ostruct"

group :development do
  gem "hanami-webconsole", "~> 3.1.0.rc1"
  gem "amazing_print"
  gem "yard"
  gem "maruku"
end

group :development, :test do
  gem "dotenv"
  gem "standard"
  gem "irb"
  gem "pry"
  gem "launchy"
  gem "rouge"
end

group :cli, :development do
  gem "hanami-reloader", "~> 3.1.0.rc1"
end

group :cli, :development, :test do
  gem "hanami-rspec", "~> 3.1.0.rc1"
end

group :test do
  # Database
  gem "database_cleaner-sequel"
  gem "rom-factory", "~> 0.14"

  # Web integration
  gem "capybara"
  gem "rack-test"
  gem "cuprite", "~> 1.0"

  gem "mimemagic", "~> 0.4.3"
  gem "webmock", "~> 4.4.1"
end

gem "openssl", "~> 4.0", ">= 3.3.1"
gem "uri", "~> 1.0", ">= 1.0.4"
