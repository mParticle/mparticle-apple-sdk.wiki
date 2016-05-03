## Manual Installation

Follow the steps below if you'd prefer to include the SDK manually without a dependency manager.  

1. Navigate to the [releases section](https://github.com/mParticle/mparticle-apple-sdk-private/releases) and download the `mParticle_Apple_SDK.framework.zip` attached to the latest release.
2. Extract the `.zip` and place the included `mParticle_Apple_SDK.framework` file in your project directory. Note that the framework should be located in the same directory as your project (.xcodeproj or .xcworkspace), or in a nested directory
3. In Xcode go to the `Embedded Binaries` section under the **General** configuration tab of your project and add the `mParticle_Apple_SDK.framework`
4. Add the following required dependencies to `Linked Frameworks and Libraries`:
    * `Accounts.framework`
    * `CoreGraphics.framework`
    * `CoreTelephony.framework`
    * `Foundation.framework`
    * `libc++`
    * `libsqlite3`
    * `libz`
    * `Security.framework`
    * `SystemConfiguration.framework`
    * `UIKit.framework`
5. The following libraries should be included in your project, but can be marked as *optional*:
    * `AdSupport.framework`
    * `iAd.framework`
6. The following library is *optional*:
    * `CoreLocation.framework` \- Include it if location tracking features are needed