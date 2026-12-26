source "https://rubygems.org"

gemspec

gem "rake"
gem "minitest", "~> 5.0"
gem 'minitest-reporters'

def get_env(name)
  (ENV[name] && !ENV[name].empty?) ? ENV[name] : nil
end

gem 'rails', get_env("RAILS_VERSION")

db_gem = get_env("DB_GEM") || "sqlite3"
gem db_gem, get_env("DB_GEM_VERSION")
