# MSSDK · MAX

适用于使用 MAX 聚合的 iOS 游戏。支持 iOS 13 及以上。Google 与 Google Ad Manager 共用 Google Mobile Ads 13.3.0。

同一个 Target 只选用一种接入方式和一套聚合。迁移时移除原有的 MSSDK、聚合 SDK 和 Adapter，避免重复链接。

## 通过 Swift Package Manager 接入

1. 选择 **File → Add Package Dependencies…**，粘贴下面的仓库地址并选择版本 `5.0.1`。
2. 将唯一的产品 `MSSDKMax` 添加到调用 MSSDK 的游戏 Target。它会自动引入 MSSDK 5.0.1.0 和 AppLovin MAX 13.6.2。
3. 在该 Target 的 **Other Linker Flags** 中保留 `$(inherited)` 和 `-ObjC`，让静态库的 Objective-C 分类也能被加载。
4. 按游戏的广告配置填写 [Google Mobile Ads 应用 ID](https://developers.google.com/admob/ios/quick-start) 及所用广告平台要求的 Info.plist 项。

```text
https://github.com/Avid-ly/iOS-MSSDK-Max.git
```

## 通过 CocoaPods 接入

[MSSDKMax.podspec](MSSDKMax.podspec) 发布到 Avid-ly 的 Specs 索引后，按以下示例接入。聚合 Pod 与 SPM 共用 `5.0.1` 标签，依赖核心 Pod `MSSDK 5.0.1.0`。该标签中没有 Podspec，请通过 Specs 索引安装，避免在 Podfile 中直接指定 `:git`。

```ruby
source 'https://github.com/Avid-ly/iOS-CocoaPods-Spec.git'
source 'https://github.com/CocoaPods/Specs.git'

target 'Game' do
  use_frameworks!
  pod 'MSSDKMax', '5.0.1'
end
```

将 `Game` 换成实际 Target 名，运行 `pod install --repo-update`，打开生成的 `.xcworkspace`。保留 `$(inherited)` 和 `-ObjC`，按广告平台要求配置 Info.plist。

## 检查接入

原有 MSSDK 初始化和广告调用方式保持不变。Objective-C 使用 `#import <MSSDK/MSSDK.h>`，Swift 使用 `import MSSDK`。在调试环境下调用 `[MSSDK sdkNetwork]`，预期返回 `MAX`。

## CocoaPods 测试版本

以下 14 个 Adapter 按 MSSDK 5.0.1.0 的 CocoaPods 版本列出。部分 SPM 标签写法不同，发布前会与 CocoaPods 的真机和模拟器二进制逐一比对。

| Adapter | CocoaPods 版本 |
| --- | --- |
| AppLovinMediationGoogleAdapter | 13.3.0.0 |
| AppLovinMediationGoogleAdManagerAdapter | 13.3.0.0 |
| AppLovinMediationIronSourceAdapter | 9.4.1.0.0 |
| AppLovinMediationFacebookAdapter | 6.21.1.0 |
| AppLovinMediationChartboostAdapter | 9.12.0.0 |
| AppLovinMediationFyberAdapter | 8.4.7.0 |
| AppLovinMediationInMobiAdapter | 11.3.0.0 |
| AppLovinMediationUnityAdsAdapter | 4.18.1.0 |
| AppLovinMediationVungleAdapter | 7.7.3.0 |
| AppLovinMediationByteDanceAdapter | 8.0.0.8.0 |
| AppLovinMediationMintegralAdapter | 8.1.3.0.0 |
| AppLovinMediationBidMachineAdapter | 3.6.1.0.0 |
| AppLovinMediationMolocoAdapter | 4.6.1.1 |
| AppLovinMediationBigoAdsAdapter | 5.1.2.0 |

核心库由 [MSSDK](https://github.com/Avid-ly/iOS-MSSDK-CocoaPods) 的 SPM 标签 `5.0.1` 提供。具体依赖见 [Package.swift](Package.swift)。

Pangle 8.0.0.8 使用原厂框架和配套资源，见 [许可声明](Pangle-LICENSE.txt)。
