# cloud_functions_issue_17343_example

Demonstrates https://github.com/firebase/flutterfire/issues/17343

Run:
```shell
flutter build ipa --release --suppress-analytics
```

and observe the following error:
```
Swift Compiler Error (Xcode): Extra argument 'app' in call
<REDACTED>/.pub-cache/hosted/pub.dev/cloud_functions-5.5.0/ios/cloud_functions/Sources/cloud_functions/FirebaseFunctionsPlugin.swift:109:45


Swift Compiler Error (Xcode): Extra argument 'app' in call
<REDACTED>/.pub-cache/hosted/pub.dev/cloud_functions-5.5.0/ios/cloud_functions/Sources/cloud_functions/FirebaseFunctionsPlugin.swift:155:36


Encountered error while archiving for device.
```

Compare the `Podfile.lock` with `Podfile.lock.bak` to see the difference with and without the offending dependencies:
```
pod 'FirebaseAppCheck'
pod 'GoogleUtilities', :modular_headers => true
```
