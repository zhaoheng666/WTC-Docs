# Aptoide 渠道支付接入

## 基本信息

- 适用范围：Android / Aptoide 渠道包，目前仅 CV（`res_oldvegas`）
- 对应 OpenSpec 变更：`openspec/changes/add-aptoide-billing-channel/`
- Aptoide Billing SDK：`com.aptoide:android-aptoide-billing:1.5.0`（固定版本）
- 官方文档：[Android Billing SDK 总览](https://docs.connect.aptoide.com/docs/overview-android-aptoide-billing-sdk)

> 本文第一部分是接入方案与出包说明，第二部分是 Aptoide 账号注册与沙盒账号的完整流程，第三部分是测试清单和已知问题。

---

# 一、接入方案

## 1. 渠道包是什么

Aptoide 是独立的第三方安卓应用商店，与 Google Play 没有隶属关系。渠道包是同一份代码、同一个包名、同一把签名，只把**支付换成 Aptoide**的 APK。

| 项 | Google 包 | Aptoide 包 |
| --- | --- | --- |
| 包名 | `com.zentertain.classicvegasslots` | 相同 |
| 签名 | `bigcasino.keystore` | 相同（已与 Google Play 线上包核对一致） |
| versionCode | 65（以 googleplay flavor 为准） | `100000 + googleplay versionCode`，例如 100065 |
| versionName | 2.3.27 | 与 Google 包一致 |
| 产物 | aab，`activity`、`slot` 走资源包分包 | **全量 APK**（Aptoide 后台不接受 aab） |
| 支付库 | Google Play Billing 8.0.0 | Aptoide Billing SDK 1.5.0 |
| 其它 Google 依赖 | Firebase、Google 登录、AdMob 等 | 保持原样，不处理 |

## 2. 购买流程

支付链路的 JNI、C++、JSB 三层与渠道无关，没有改动。新增的只是 Java 层的一个支付渠道。

```text
JS StoreMan.buyProduct
  → jsb_wtc.storeHelper.purchase
  → ZenIAPHandlerAndroid.cpp → ZenSDKJNIBridge.java
  → ZenPaymentChannelManager（按配置里的类名反射创建渠道）
  → ZenPaymentChannelAptoide（Aptoide Billing SDK）
       ├─ 装了 Aptoide 钱包：调起钱包应用的支付界面
       └─ 没装钱包：SDK 内置网页支付 / 提示安装钱包

回调：{purchaseId, productId, receipt, signature}
  → JS onBuyProductCompleted → c2s_verify_purchase
  → 服务器向 Aptoide 校验 → 发货
  → JS 调 storeHelper.consume(purchaseToken) → Aptoide consumeAsync
```

关键约束：

| 约束 | 说明 |
| --- | --- |
| consume 时机 | 服务器校验通过、发货之后才 consume，与 Google 渠道一致 |
| 48 小时规则 | 订单 48 小时内未 consume，Aptoide 自动退款（沙盒环境为 5 分钟） |
| 线程 | `launchBillingFlow` 必须在非主线程调用，主线程调用会崩溃 |
| 一个包只注册一个渠道 | 管理器会把查商品请求广播给所有已注册渠道 |
| 订阅 | 不支持（Aptoide 订阅功能仍在开发中，JS 侧本来也没有订阅逻辑） |

## 3. 代码改动清单

### Native

| 位置 | 改动 |
| --- | --- |
| `libZenSDK/thirdparty/android/libPayAptoide/`（新增，libZenSDK 子模块） | `ZenPaymentChannelAptoide`、`ZenPaymentChannelConfigAptoide`、`PurchaseDataAptoide` |
| `app/src/aptoide/.../Main.java`（新增） | 平台名仍为 google，商店渠道设为 aptoide，只注册 Aptoide 支付，配置公钥 |
| `app/src/aptoide/AndroidManifest.xml`（新增） | 移除 `com.android.vending.BILLING` 权限和 Amazon 接收器 |
| `app/src/googleplay/.../Main.java` | 从 `src/main` 移过来，内容不变 |
| `PlatformController.java` | 新增 `setStoreChannel()` / `getStoreChannel()`，默认 `google` |
| `settings.gradle` | 加入 `:libPayAptoide` |
| `res_oldvegas/flavor/gradle/build.gradle` | 新增 `aptoide_old_vegas` flavor，支付依赖按 flavor 引入 |

`ZenPaymentChannelAptoide` 与 Google 渠道的差异：

| 项 | Google | Aptoide |
| --- | --- | --- |
| 订单状态 | `PURCHASED = 1` | **`0 = 已购买`，`1 = 已取消`**，代码只处理 0 |
| receipt | 直接用 Google 返回的 originalJson | 同样直接用 SDK 的 originalJson 原文 |
| 拉起支付 | 主线程 | 新开后台线程 |
| 连接 | 断线后重连一次 | 连接过程中的请求排队，连接成功后依次执行，避免重复 `startConnection` |
| 订阅 | `.sub` 后缀识别 | 不支持 |

### JS

| 文件 | 改动 |
| --- | --- |
| `src/common/util/DeviceInfo.js` | 新增 `getStoreChannel()`、`isAptoideStore()` |
| `src/common/protocol/C2SLogin.js`、`src/common/model/PlayerMan.js` | 登录请求新增 `appStore` 字段 |
| `src/store/protocol/C2SVerifyPurchase.js`、`src/store/model/StoreMan.js` | 校验请求新增 `appStore` 字段 |
| `src/log/model/MarketBIMan.js` | Aptoide 包的 BI 支付渠道上报为 `aptoide` |

`getStoreChannel()` 通过 `jsb.reflection` 调 native 的 `PlatformController.getStoreChannel()`。旧 native 包没有这个方法时自动回退为 `google`，所以 JS 改动可以随资源先发布。

### 为什么新增 appStore，而不是新增 platformType

Aptoide 包的 `platformType` 仍是 GOOGLE(3)，平台名仍是 `google`，所以配置读取、Adjust、登录、各种开关都不用动；`appStore` 是独立字段，服务器只在校验购买时按它分流。

## 4. 协议约定（给服务器）

### appStore 字段

`c2s_login` 和 `c2s_verify_purchase` 都带 `appStore`，所有平台都发送：

| 取值 | 含义 |
| --- | --- |
| `google` | Android Google 包（旧 native 包读不到时也是它） |
| `aptoide` | Android Aptoide 包 |
| `ios` | iOS |
| `facebook` | Web / Facebook |

补单（客户端未消费订单、服务器积压订单）重新校验走同一个方法，同样会带上。

### receipt 结构

`c2s_verify_purchase.receipt` 在 Aptoide 包里是 **SDK 返回的 originalJson 原文**，客户端不做任何加工：

```json
{"orderId":"5YMO2HADPYSYNX7O","packageName":"com.zentertain.classicvegasslots","productId":"com.superant.classicvegas.chips1","purchaseTime":1794452779418,"purchaseToken":"catappult.inapp.purchase.THYNV45EUCRUWYV6","purchaseState":0}
```

| 字段 | 说明 |
| --- | --- |
| `receipt` | originalJson 原文。**签名的原文就是它，必须逐字节原样使用**，不能重新序列化、改字段顺序或增删字段 |
| `signature`（协议外层） | SDK 返回的签名，Base64 编码，算法 **SHA1withRSA**，公钥是 Aptoide Connect 后台的 Public Key；**不能用 Google 公钥验证** |
| `transactionId`（协议外层） | 等于 `orderId` |
| `purchaseToken` | 在 receipt 里，JS 靠它调 consume（`StoreMan.js` 的 `_getPurchaseToken`） |
| `developerPayload` 等 | 只在有值时出现，解析时按"可能不存在"处理 |

验签方式：`SHA1withRSA.verify(publicKey, receipt 的 UTF-8 字节, Base64 解码后的 signature)`。SDK 自己在购买回调和查询未消耗订单两条路径上也是这样验的。

已用真实沙盒订单验证（2026-11-12，订单 `5YMO2HADPYSYNX7O`）：

| 被验签的内容 | 结果 |
| --- | --- |
| SDK 的 originalJson 原文 | 验签通过 |
| 客户端自行拼装的 JSON（早期实现，多了 `store` 字段、字段顺序不同） | 验签失败，服务器返回 3100 |

早期实现曾自行拼装 receipt，原因是担心官方文档示例里字段名带空格。实测 originalJson 的字段名是正常的，所以改为直接透传原文。

为防止 originalJson 里没有 `purchaseToken` 这个 key（查询未消耗订单时 SDK 兼容 `token` 和 `purchaseToken` 两种写法），Java 层另外记录了 `orderId → purchaseToken`：JS 取不到 token 时会退回用 orderId 调 consume，Java 层再换回真正的 token。

### 服务器校验接口

服务器目前用公钥在本地验签（见上）。Aptoide 另外提供下面的接口，可用于确认订单的消耗、退款状态：

| 用途 | 接口 | 说明 |
| --- | --- | --- |
| 校验购买 | `GET https://api.catappult.io/productv2/8.20250505/google/inapp/v3/applications/{packageName}/purchases/products/{sku}/tokens/{purchaseToken}` | 不需要鉴权，返回 200 即有效；返回格式仿 Google androidpublisher |
| 服务器 consume（可选兜底） | `POST` 同路径加 `/consume` | 需要 `Api-Key` 头，要求有重试机制 |
| 退款订单、实时通知 | Voided Purchases API、RTDN | 建议二期接入 |

三个路径参数分别对应 receipt 里的 `packageName`、`productId`、`purchaseToken`。校验返回里 `purchaseState` 为 0 表示购买成功，`consumptionState` 为 0 表示待消耗。

参考：[服务器校验接口](https://docs.connect.aptoide.com/apis/purchase-verification)、[consume 接口](https://docs.connect.aptoide.com/apis/consume)。

## 5. 出包

### 本机

脚本：`/Users/gaoyachuang/Desktop/project/build_apk_local.py`（仅本机使用，已加入该仓库的 `.gitignore`）。

```bash
cd /Users/gaoyachuang/Desktop/project
python build_apk_local.py res_oldvegas aptoide debug     # Aptoide debug 全量 APK
python build_apk_local.py res_oldvegas aptoide release   # Aptoide release 全量 APK
python build_apk_local.py res_oldvegas googleplay debug  # Google debug APK
```

参数依次是：风格目录、渠道（`googleplay` / `aptoide`）、模式（`debug` / `release`），都有默认值。默认**不**重新打包 JS、不发布资源、不拷贝资源到 `app/assets`，需要时用 `--with-js`、`--with-res`、`--with-assets` 开启；`--skip-ndk` 跳过 so 编译，`--only-gradle` 只重打 gradle。`--dry-run` 只打印命令。

### 打包机

打包机调用的是仓库里的 `jenkins_tools/build_release.sh` 和 `build_debug.sh`，**调用方式不变，不需要加渠道参数**：

| 风格 | release 产物 | debug 产物 |
| --- | --- | --- |
| CV | Google aab + **Aptoide APK**（`OldVegasCasino-aptoide-release.apk`） | Google APK + Aptoide APK |
| 其它风格 | Google aab | Google APK |

`build_apk.py` 打包完成的飞书通知里，CV 会多一行 `Aptoide:` 链接，`production:` 仍是 Google 包。

打包机上线前要确认：

1. **先推 libZenSDK 子模块，再推主仓库**。`libPayAptoide` 在子模块里，缺了它连 Google 包也打不出来。
2. 打包机能访问 Maven Central，首次构建需要下载 Aptoide SDK 及其依赖。
3. Jenkins 的产物归档规则如果只匹配 `*.aab`，要补上 `*.apk`。

### 全量 APK 的实现

CV release 正常会把 `activity`、`slot` 移到资源包目录 `asset_pack_install_time/src/main/assets`（Google aab 靠 `assetPacks` 带上）。Aptoide flavor 把这个目录直接并入自己的 assets，所以 APK 是全量的。

如果需要手动出 Aptoide 的 aab（正常用不到），必须与 APK **分两次执行 gradle**：aab 时 build.gradle 不再合并资源包目录，同一次调用同时请求 bundle 和 assemble 会直接报错。

### PSV：包名、签名、versionCode

Aptoide 要求渠道包满足 PSV：

| 要求 | CV 现状 |
| --- | --- |
| P：包名与 Google Play 相同 | 满足 |
| S：签名与 Google Play 相同 | 满足。Google Play 线上包（versionCode 65）的证书 SHA-256 与 `bigcasino.keystore` 一致：`1b3e75be0de7ba518a0fbdd18bbc899d789d9a12025e401f0b5b936484081ed3` |
| V：versionCode 比 Google Play 高 | 满足，100000 + Google 版本号 |

签名一致，所以 Aptoide APK 本地签名后可以直接上传，**不需要**走"aab 传 Google Play 内部测试，再下载 Google 签名的 APK"那条路。

其它风格（DH、VS、DHX）在 Google Play 上是独立应用，接入时要各自重新核对。核对方法：从装了 Google Play 版的手机拉出 APK，用 `apksigner verify --print-certs` 看 `Signer #1 certificate SHA-256 digest`。

---

# 二、Aptoide 账号与沙盒账号流程

整体顺序：**注册开发者账号 → 添加应用并验证所有权 → 配置商品和公钥 → 开启登录确认 → 准备测试钱包 → 加入沙盒 → 测试购买**。

## 1. 注册开发者账号

入口：[connect.aptoide.com/register](https://connect.aptoide.com/register)

1. 用邮箱加密码注册，或用 Google 账号注册。
2. 勾选同意 Certified Developer Distribution Agreement 和 Terms and Conditions，点 Register。
3. 注册后到邮箱点确认链接，激活账号。
4. 补充公司信息：公司名称、地址、注册国家（必填）。
5. 邮箱注册后**不能修改**，请使用团队共用的邮箱。

建议用 **CV 在 Google Play 后台登记的"支持邮箱"** 来注册。后面验证应用所有权时，邮箱一致可以自动通过；不一致则要走邮件确认。

## 2. 开启登录确认（2FA）

**沙盒环境必须先开启**，否则看不到沙盒支付选项。

1. 控制台右上角齿轮图标 → **Security and Login**。
2. 选择登录验证方式：邮箱验证码，或验证器 App（如 Google Authenticator，官方推荐后者）。
3. 保存后重新登录一次，确认验证码流程生效。

参考：[Security and Login](https://docs.connect.aptoide.com/docs/security-and-login)。

## 3. 添加应用并验证所有权

**沙盒环境要求你拥有该应用，验证通过后才能在钱包里看到"沙盒"支付方式。**

1. 顶部菜单点 **Add App** → 选择 **Android**。
2. "Is your app in Google Play?" 选 **Yes**，填包名 `com.zentertain.classicvegasslots`（或贴 Google Play 链接）。
3. 进入提交表单，先完成 **Prove ownership**：
   - 注册邮箱与应用的 Google Play 支持邮箱一致：自动通过；
   - 不一致：Aptoide 给支持邮箱发确认邮件，点邮件里的链接（链接有时效，尽快点）。
4. 所有权通过后应用状态变为 Approved。

参考：[Ownership](https://docs.connect.aptoide.com/docs/app-ownership)。

## 4. 配置商品和公钥

控制台 → **Apps** → 选择应用：

| 项 | 位置 | 说明 |
| --- | --- | --- |
| 公钥 | 提交表单的 **Billing Integration** 区块（Public Key） | 配到 `app/src/aptoide/.../Main.java` 的 `APTOIDE_PUBLIC_KEY`；公钥不对会导致 SDK 返回 `DEVELOPER_ERROR (5)` |
| 内购商品 | **In-App Products** 标签 | 见下文 |
| 沙盒 | **Apps → Sandbox** | 见下一节 |

### 商品同步

包名与 Google Play 相同，所以可以让 Aptoide 从 Google Play 同步商品，不用手动一个个建：

| 方式 | 做法 | 说明 |
| --- | --- | --- |
| 自动同步 | 打开 Automatic Synchronization of In-App Products 开关 | 用户购买了后台还没有的商品时才去补；之后价格每周刷新 |
| **预加载（推荐）** | Preload (CSV)，上传只有 `Product ID` 一列的 CSV，一行一个 SKU | 最多 5 分钟出现在列表里。客户端一进商城就会查全部商品价格，只开自动同步不够 |
| 导入 Google Play 的商品 CSV | 从 Play 后台导出商品列表，在 In-App Products 点 Import CSV | 导入后属于手动商品，价格不会自动同步 |
| 手动添加 | 逐个填 ID、标题、描述、参考价 | 价格要自己维护 |

注意：

1. **商品 ID 只允许小写字母、数字、下划线和点。** SKU 由服务器下发，上线前确认有没有大写或连字符。
2. 同步过来的价格要抽查：Google Play 返回的价格有的国家含税、有的不含税。
3. 自动拉价格只支持 14 个国家（BR、DE、FR、GB、HK、ID、IE、IN、JP、KR、MX、RU、SE、US），其它国家按参考价实时换算。
4. 商品 ID 与 Google 保持一致，服务器的商城配置才能复用。

参考：[In-App Products](https://docs.connect.aptoide.com/docs/in-app-products)。

## 5. 准备测试钱包

沙盒测试用的是 **Aptoide Wallet** 应用里的钱包地址。

### 安装钱包

在测试手机上安装 Aptoide Wallet：[下载地址](https://appcoins-wallet.en.aptoide.com/app)。

### 创建测试专用钱包地址（可选）

安装后默认就有一个主钱包地址。建议另建一个专门测试用的：

1. 打开 Aptoide Wallet，点右上角齿轮（设置）。
2. 点 **Manage Wallet**。
3. 点 Manage Wallet 右侧的 **⋮** → **New Wallet**。
4. 输入钱包名称，点 **Submit**。
5. 复制这个钱包的地址，下一步要用。具体在界面哪个位置复制，官方文档没有写，以钱包应用为准。

## 6. 把钱包加入沙盒

1. 登录 Aptoide Connect 控制台 → **Apps** → **Sandbox**。也可以在应用提交表单里直接进入 Sandbox 菜单。
2. 点 **Add**，粘贴上一步复制的测试钱包地址，再点 **Add**。
3. 列表里会显示 Added（添加时间）、Expiration（过期时间）、Active（开关）。

| 规则 | 说明 |
| --- | --- |
| 有效期 | **添加 30 天后自动变为 Inactive**，变回普通钱包，不能再用沙盒 |
| 重新启用 | 手动把 Active 开关切回去 |
| 前提 | 必须拥有该应用（所有权已验证）；必须已开启登录确认；必须已添加内购商品 |
| 可管理 | 一个账号下可以添加多个钱包地址，各自独立开关 |

参考：[Testing your in-app purchases (Sandbox)](https://docs.connect.aptoide.com/docs/testing-your-in-app-purchases)。

## 7. 在游戏里测试沙盒购买

### 测试包准备

1. 安装 Aptoide 渠道包。包名与 Google 包相同、签名相同、versionCode 更高，所以**可以直接覆盖安装在 Google 版之上**；反过来想换回 Google 版必须先卸载，系统不允许降级。
2. 保证公钥是正式公钥，不是占位值。
3. 测试用的钱包要在手机上处于使用状态。

### 购买步骤

1. 打开游戏，进入商城，选择要购买的商品。
2. 拉起支付后，**往下滑，选择 Sandbox 支付方式**。
3. 完成后会弹出"购买完成"的提示，游戏里应该收到商品。
4. 到控制台 **Wallet** 页面，勾选 **Only display sandbox transactions**，确认能看到这笔沙盒交易。

### 沙盒与正式环境的区别

| 项 | 沙盒 | 正式 |
| --- | --- | --- |
| 扣款 | 不扣款 | 真实扣款 |
| 订单 consume 时限 | **5 分钟**，超时自动退款 | 48 小时 |
| 订阅续期 | 缩短为 5～30 分钟（订阅功能仍在开发中，我们不涉及） | 正常周期 |

沙盒时限只有 5 分钟，所以**服务器校验和 consume 必须在 5 分钟内完成**。联调时如果断点调试或服务器没响应，订单会被自动退款，看起来像"买了没到账"。

### 信用卡和外部支付的真实测试

要测信用卡、外部支付（Google Pay、Amazon Pay 等）需要真实扣款。测完联系 Aptoide 客服申请退款，官方说明不会向开发者收取测试费用。

---

# 三、测试清单与已知问题

## 1. 上线前测试清单

来自 Aptoide 官方的 [Required Tests & Checklist](https://docs.connect.aptoide.com/docs/required-tests-checklist)，结合我们的情况：

| 场景 | 预期 | 状态 |
| --- | --- | --- |
| 价格本地化 | 商城价格与 Aptoide 钱包里设置的币种一致。改钱包币种后回到游戏验证 | 未测 |
| 沙盒支付成功 | 完整走通：发起 → 回调 → 服务器校验 → 发货 → consume | 未测 |
| 用户取消 | 点返回或取消，游戏回到上一状态，没有 loading 卡死或崩溃 | 未测 |
| 中断后补单 | 点支付后立刻强杀游戏，重启后在登录、商城或大厅检查点取回未消耗订单，重新校验、发货并 consume | 未测 |
| 没装钱包 | 走网页支付或提示安装钱包，不崩溃 | 未测 |
| 渠道字段 | 抓包确认 `c2s_login.appStore`、`c2s_verify_purchase.appStore` 为 `aptoide`；Google 包为 `google` | 未测 |
| Google 包不受影响 | aab 的依赖、manifest、versionCode 与改动前一致 | 仅核对过 manifest 和依赖，整包未比对 |

已验证的内容：

- Aptoide debug APK 能构建，包名、versionCode（100065）、签名、权限、包内类都符合预期（含 Aptoide SDK，不含 Google Billing 和 Amazon IAP）。
- 在 OnePlus 7T（Android 12，Aptoide 钱包 5.0.4）上能拉起钱包的支付界面。
- 以上都**没有**包含完整的沙盒购买流程。

## 2. 上架提交

1. 确认账号有有效订阅：**69 USD 或 69 EUR 每年**，没有订阅 Aptoide 不会审核手动提交的 Android 应用。
2. 提交表单里依次完成：Android 开发者身份验证、所有权、Billing Integration、App Files（上传全量 APK）、分发国家、分发渠道、应用信息、上线时间、合规表单。
3. 因为应用在 Google Play 上，应用信息和素材由 Aptoide 自动从 Google Play 抓取，只需核对。
4. 建议至少在计划上线日**一周前**提交审核。审核会测试内购流程。

### Google 的开发者验证（Android Developer Verification）

Google 要求在认证设备上，应用必须由已验证的开发者注册后才能安装和更新。官方文档的时间线是：2026-09-30 起在巴西、印尼、新加坡、泰国对首批商店强制执行，其中 Xiaomi GetApps 和 OPPO App Market 是 Aptoide 的合作商店；2027 年扩展到全球。

CV 的包名在 Google Play 上，同一把签名，通常会被 Google 自动注册。需要到 Play Console 的 **Android developer verification** 页面确认每个包名的状态，这件事只能由我们自己向 Google 完成，Aptoide 无法代办。

### Play 的"自动保护"

如果开启，用户从非 Google Play 渠道安装后会弹出"Get this app from Play"。CV 的 Play Console "由 Google Play 提供保护"页面截图里显示"自动保护服务已关闭"，不需要处理；其它风格接入时各自确认。

## 3. 已知问题与待办

### 支付弹窗先竖屏再转回横屏

在装了 Aptoide 钱包的手机上，点购买后支付弹窗会有一次旋转。

| 项 | 结论 |
| --- | --- |
| 原因 | 旋转的是 **Aptoide 钱包应用**自己的支付界面（`com.appcoins.wallet` 的 `WebViewPaymentActivity`），它没有声明屏幕方向。手机关闭自动旋转时先以竖屏启动，之后钱包把方向锁成横屏，界面被销毁重建并播放旋转动画 |
| 是否能修 | 我们的包无法控制。曾在 SDK 的支付界面上加 `screenOrientation="behind"` 验证，**无效，已还原** |
| 建议 | 反馈给 Aptoide；验证时可开启手机自动旋转对比 |

### 其它

| 项 | 说明 |
| --- | --- |
| 评分、更新跳转 | Aptoide 包内的评分和更新仍然跳到 Google Play（`market://`、Adjust 链接、Play 网页链接）。Aptoide 包的 versionCode 比 Play 高，被引导到 Play 后看不到可更新版本，强更时可能卡住。本次未处理，等拿到 Aptoide 应用页地址后再改 |
| 没有 Google 服务的设备 | Google 登录、FCM 推送、AdMob、GAID 在没有 Play 服务的设备上不可用，包内保留这些依赖，登录逻辑保持原样 |
| 现有 Google 渠道的 bug | PENDING 订单被忽略、购买失败的 `errorInfo` 为空、切回前台补单不生效、C++ `StoreMan::onConsume` 是空实现等，Aptoide 渠道沿用同一套约定，暂不处理，详见 OpenSpec 的 `tasks.md` 第 6 节 |
| 其它风格 | DH、VS、DHX 尚未接入，照搬 CV 的做法，签名各自核对 |

## 4. 相关文档

- [IAP错误码梳理](/native/IAP错误码梳理)
- [Android SDK 升级记录（AppVersion 100109）](/native/CHANGELOG-android-sdk-upgrade-100109)
- Aptoide 官方：[接入总览](https://docs.connect.aptoide.com/docs/overview-android-aptoide-billing-sdk)、[Google Play 迁移指南](https://docs.connect.aptoide.com/docs/migration-from-google-play-billing-sdk-to-aptoide-billing-sdk)、[PSV 规则](https://docs.connect.aptoide.com/docs/psv)、[上架流程](https://docs.connect.aptoide.com/docs/app-submission-overview)、[接入流程指南](https://docs.connect.aptoide.com/docs/onboarding)
