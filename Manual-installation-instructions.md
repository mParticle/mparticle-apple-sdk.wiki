# mParticle Apple SDK

## Installation

This version of the mParticle-Apple-SDK has been deployed as a binary framework included with this documentation. The framework file name is `mParticle_Apple_SDK.framework` and can be found in the `mParticle_Apple_SDK_5.5.1` directory. This SDK is equivalent to release version 5.5.1 available on GitHub (https://github.com/mParticle/mparticle-apple-sdk/tree/5.5.1)

### Manual Installation

1. Place the the `mParticle_Apple_SDK.framework` file in your project directory. Note that the framework should be located in the same directory as your project (.xcodeproj or .xcworkspace) or in a nested directory
2. In Xcode go to the `Embedded Binaries` section under the **General** configuration tab of your project and add the `mParticle_Apple_SDK.framework`
3. Add the following required dependencies to `Linked Frameworks and Libraries`:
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
4. The following libraries should be included in your project, but can be marked as *optional*:
    * `AdSupport.framework`
    * `iAd.framework`
5. The following library is *optional*:
    * `CoreLocation.framework` \- Include it if location tracking features are needed