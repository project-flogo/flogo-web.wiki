## List all the running instances

1. [Main Flogo Web Instance](http://ec2-52-53-190-146.us-west-1.compute.amazonaws.com)
  
  This instance is the main instance, used for demo.

  **Short URL** [http://goo.gl/hbJn1F](http://goo.gl/hbJn1F)

  ![image](https://chart.googleapis.com/chart?cht=qr&chs=100x100&choe=UTF-8&chld=H|0&chl=http://goo.gl/hbJn1F)

1. [Backup 1 Flogo Web Instance](http://ec2-52-53-172-155.us-west-1.compute.amazonaws.com)
  
  This instance is the first backup instance, used for backup.

  **Short URL** [http://goo.gl/CSEUDU](http://goo.gl/CSEUDU)

  ![image](https://chart.googleapis.com/chart?cht=qr&chs=100x100&choe=UTF-8&chld=H|0&chl=http://goo.gl/CSEUDU)

1. [Backup 2 Flogo Web Instance](http://ec2-52-53-205-24.us-west-1.compute.amazonaws.com)
  
  This instance is the second backup instance, used for backup.

  **Short URL** [http://goo.gl/0Yr2Rp](http://goo.gl/0Yr2Rp)
  
  ![image](https://chart.googleapis.com/chart?cht=qr&chs=100x100&choe=UTF-8&chld=H|0&chl=http://goo.gl/0Yr2Rp)
1. [Test Flogo Web Instance](http://ec2-54-67-30-216.us-west-1.compute.amazonaws.com)
  
  This instance is used for develop team to test

  **Short URL** [http://goo.gl/Sqojux](http://goo.gl/Sqojux)
  
  ![image](https://chart.googleapis.com/chart?cht=qr&chs=100x100&choe=UTF-8&chld=H|0&chl=http://goo.gl/Sqojux)

## Slack bots

This is how the bots are configured in Flogo slack team (flogo.slack.com):

* `@flogo` (and slash commands or `/flogo` commands) - [Main Flogo Web Instance](http://ec2-52-53-190-146.us-west-1.compute.amazonaws.com)
* `@floyd` - [Backup 1 Flogo Web Instance](http://ec2-52-53-172-155.us-west-1.compute.amazonaws.com)
* `@floy2` - [Backup 2 Flogo Web Instance](http://ec2-52-53-205-24.us-west-1.compute.amazonaws.com)

## Connect and update all the running instances

* **main** `sudo ssh -i "flogo-server-admin.pem" ubuntu@ec2-52-53-190-146.us-west-1.compute.amazonaws.com`
* **backup 1** `sudo ssh -i "flogo-server-admin.pem" ubuntu@ec2-52-53-172-155.us-west-1.compute.amazonaws.com`
* **backup 2** `sudo ssh -i "flogo-server-admin.pem" ubuntu@ec2-52-53-205-24.us-west-1.compute.amazonaws.com`
* **test 1** `sudo ssh -i "flogo-server-admin.pem" ubuntu@ec2-54-67-30-216.us-west-1.compute.amazonaws.com`

## Enable slackbot

Inside instance make sure slack-integration `.env` exists and has the correct API token configured/uncommented for that instance. You can base on `.env.sample` file in the same location. More instructions to use the `.env.sample` in the [AWS deploy page](https://github.com/TIBCOSoftware/flogo-web/wiki/Deploy-to-AWS#step-12-configure-slack-bot).