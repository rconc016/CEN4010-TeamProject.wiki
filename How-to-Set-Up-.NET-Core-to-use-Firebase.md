# How to Set Up .NET Core to use Firebase

## Introduction

In order to use the Google.Cloud.Firestore Library with a .NET Core project, you must first authenticate your application. Differently from their Web SDK which authenticates using the Firebase application's API key, C# projects must authenticate by using a service account credentials file downloaded directly from the Firebase project's website.

## Creating a new Firebase credentials file

Navigate to your project's Settings -> Service accounts -> Firebase Admin SDK and click on the "Generate new private key" button. This will download a JSON file containing your project's credentials to your device. Keep this file in a secure location, as this can let anybody authenticate against your Firebase application.

Now, create a new environment variable in your computer named GOOGLE_APPLICATION_CREDENTIALS and set it to the path of your credentials JSON file. The Firebase library will automatically attempt to find this environment variable in your system when connecting to your Firebase project. For more information you can visit [https://firebase.google.com/docs/firestore/quickstart](https://firebase.google.com/docs/firestore/quickstart).

## Decrypting the credentials file

For this project, the credentials file has already been created, however, because of the sensitive information stored in the file it has been encrypted using [transcrypt](https://github.com/elasticdog/transcrypt). This allows us to upload sensitive files to a public repository while protecting its contents.

In order to decrypt the files to allow Firebase to read the credentials file, you must navigate to the repository's root directory and execute the following command in a bash terminal:
`transcrypt -c CRYPT -p PASSWORD`
where the CRYPT and PASSWORD values are the same ones used to encrypt the files. For security reasons, these values are not to be publicly listed. If you need these values, please contact [rconc016](https://github.com/rconc016). 

If you are using Linux or Mac OS, the default terminal should be able to use transcrypt. If you are on Windows, you can download Git Bash from [https://git-scm.com/download/win](https://git-scm.com/download/win), or any other bash terminal you prefer.

After executing the command, the files should now be visible and usable by the Firebase library.
