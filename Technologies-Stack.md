# Amazon SQS

The easiest way i can think about to send information between pipeline layers is using SQS. [(SQS Documentation)](http://aws.amazon.com/sqs/?nc2=h_ls). For you to use this service you will need to use your own Amazon Web Services account to generate your Access Keys and setup the project with your keys. You can use the same queue names as the ones used on the project, or pick whatever name you want as long as you change the SQS names on each project AppConfig.

# MongoDB

The database used on this project is a MongoDB instance hosted by me (for now). If you want to setup this pipeline for yourself, you can simply host your own MongoDB database and change the connection parameters and credentials on the code and that should be enough for the data to be added to your database instead.
