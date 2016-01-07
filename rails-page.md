```
% rails new sample01
% cd sample01
% rails g controller users index show new
% vim app/controllers/users_controller.rb 
% vim app/config/route.db
% rails g model user name:string username:string location:string about:text
% ls -l app/models/user.rb
% ls -l db/migrate/20160107130733_create_users.rb
% rake db:migrate
% vim db/seeds.rb
```
db/seeds.rb
```
@user = User.new
@user.name = 'Ryo Suzuki'
@user.username = 'ryooopan'
@user.location = 'Kanagawa, Japan'
@user.about = 'Hello, I am Ryo. I am from database!'
@user.save

@user = User.new
@user.name = 'Shohei Aoki'
@user.username = 'moyahima'
@user.location = 'Tottori, Japan'
@user.about = 'Nice to meet you. I am from database!'
@user.save
```
```
% rake db:seeds
% vim app/controllers/users_controller.rb
```