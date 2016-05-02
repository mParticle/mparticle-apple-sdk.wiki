This page describes the process of creating a new kit.

1. Fork this repository: https://github.com/mparticle-integrations/mparticle-apple-integration-sample
1. `$ git clone https://github.com/YourOrganization/mparticle-apple-integration-sample && cd mparticle-apple-integration-sample`
1. `$ ./rename.sh "NameOfKit"` (Note: rename.sh will delete itself. If you need to get it back, run `git reset --hard HEAD^`)
1. Update `Podfile` to list your SDK as a dependency at the latest version.
1. If the kit supports Carthage, update Cartfile with your SDK. (If not, use `git rm -r` to delete the following paths: `Cartfile`, `Examples/CarthageExample`, `mParticle-TemplateName.xcodeproj`)
1. It's easiest to work out of the CocoaPods example project. `$ cd Examples/CocoaPodsExample/; pod install; open Example.xcworkspace`
1. `MPKitSample.m` (now renamed) has the meat of the code. You'll need to update it, so that mParticle can forward events to your kit. See these docs for more info: [link](http://cocoadocs.org/docsets/mParticle-Apple-SDK/6.0.2/Classes/MParticle.html)
1. Create a pull request from your fork into [mparticle-integrations/mparticle-apple-integration-sample](https://github.com/mparticle-integrations/mparticle-apple-integration-sample)

Once the new kit is ready to be released, mParticle engineers will fetch the code from your fork, and push it to `https://github.com/mparticle-integrations/mparticle-apple-integration-nameofkit`, in coordination with a release of the [mParticle Apple SDK](https://github.com/mparticle/mparticle-apple-sdk).