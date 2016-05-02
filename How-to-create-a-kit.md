This page describes the process of creating a new kit.

1. `$ git clone https://github.com/mParticle/mparticle-apple-integration-templatename && cd mparticle-apple-integration-templatename`
1. `$ ./rename.sh "NameOfKit"` (Note: rename.sh will delete itself. If you need to get it back, run `git reset --hard HEAD^`)
1. Update `Podfile` to list your SDK as a dependency at the latest version.
1. If the kit supports Carthage, update Cartfile with your SDK. (If not, use `git rm -r` to delete the following paths: `Cartfile`, `Examples/CarthageExample`, `mParticle-TemplateName.xcodeproj`)
1. It's easiest to work out of the CocoaPods example project. `$ cd Examples/CocoaPodsExample/; pod install; open Example.xcworkspace`
1. MPKitTemplateName.m (now renamed) has the meat of the code. You'll need to update it, so that mParticle can forward events to your kit. See these docs for more info: [link](http://cocoadocs.org/docsets/mParticle-Apple-SDK/6.0.2/Protocols/MPKitProtocol.html)