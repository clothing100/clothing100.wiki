There are some values that we don't want to be publicly accessible to everyone so we have "secrets." You can find these values in the settings under repository secrets. 

For our database, we don't want just anyone to be able to modify these values so we must keep our firebase config as a secret. That means when you first download the repo it won't actually work with firebase until you do the following: 

1. Create a new file in your local repo called firebaseSecret.js -> this filename is in our .gitignore so it will never be uploaded to the repo. 
2. Next copy in the value from the secret in the Settings->Secrets->Actions->FirebaseSecret. 