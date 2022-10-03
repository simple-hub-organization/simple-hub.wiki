
# Testing the app

Just run it as you would run flutter project on your phone.

You can use [demo mode](https://github.com/CyBear-Jinni/cbj_app/wiki/How-to-open-app-in-demo-mode) instructions to test the app without setting up cbj Hub.

# For developing the app

Run

`flutter pub run build_runner watch --delete-conflicting-outputs --use-polling-watcher`

If it does not work execute the following and than the command above again


`flutter clean`
`flutter pub cache repair`
`flutter pub get`
`flutter pub run build_runner clean`

and you can start coding.
Don't forget to check the [Coding guidelines](https://github.com/CyBear-Jinni/CBJ_App/wiki/Coding-guidelines).