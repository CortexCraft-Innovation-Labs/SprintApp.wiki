Deploying SprintApp to Heroku is relatively simple and only requires some additional configuration to run on the Heroku service.

1. Install the Heroku gem locally, if needed
1. Clone the repo to your local computer
1. Configure Carrierwave for Amazon S3
1. Create a Heroku app account
1. Add the Sendgrid Heroku addon, configuring for your account.
1. git push heroku master
1. Load the database into the default PostgreSQL db on Heroku
1. Seed the database
1. Open a browser to your running SprintApp instance on Heroku!

     `$> gem install heroku  `

     `$> git clone git://github.com/macfanatic/SprintApp.git sprint_app  `

     `$> cd sprint_app  `

     `$> heroku apps:create my_sprintapp --stack cedar  `

     `$> heroku addons:add sendgrid:starter  `

     `$> git push heroku master  `

     `$> heroku run rake db:schema:load  `

     `$> heroku run rake db:seed  `

     `$> heroku launch  `


