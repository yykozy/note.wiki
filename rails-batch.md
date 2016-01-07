## 概要
・runner コマンドでバッチ処理
・gem where によるスケジューリング

### taskの配置
定期的に走らせるプログラムを
```RAILS_ROOT/lib/tasks/```
の直下に作成する。
```
vim lib/tasks/hoge.rb
 
require "#{Rails.root}/app/models/fuga"
 
class Tasks::Hoge
  def self.execute
    Rails.logger.debug("Hoge EXECUTE")
    hogegege("hogehoge")
  end
 
end
```

### config/application.rb のロードパスを修正する
```
$ vi config/application.rb    # lib配下をロードするための設定 
config.autoload_paths += %W(#{config.root}/lib)
config.autoload_paths += Dir["#{config.root}/lib/**/"]
```
```
$ rails runner Tasks::DelTmpUsers.execute
```

### gem where
gemファイルを修正
```
gem ‘whenever’, :require => false
```
```
$ bundle install
$ bundle exec wheneverize
```
config/schedule.rbが作成されている
```
every 5.minutes do
  runner "Tasks::Hoge.execute"
end
```
cron登録
```
$ bundle exec whenever –update-crontab
```
