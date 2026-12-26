# MTKallBluetooth

基于 MT7922Bluetooth 拓展的 MTK 全系列蓝牙黑苹果解决方案

（旧版本，不更新）MT7922 专项在：https://github.com/angus666888/MT7922Bluetooth.git

注意⚠️：本项目仅在本人 MT7922 上测试，可以正常使用。

与 MT7922 蓝牙类似，同方案，但是适配范围更广，适用于 MTK 全系列蓝牙（参考项目：`linux/bluetooth`）。

---

##华强北 AirPods（洛达 1571AM 等）线性音量修复（`AirPodsVolumeFix`）

针对华强北 AirPods Pro 2（如洛达 AB1571AM 方案）在 macOS 上音量无法线性调节、且开盖主动回连会锁死硬件 DAC 音量的问题，驱动内置纯内核层修复：

- **内核层 AACP 硬件 DAC 解锁**：自动在现有 ACL 通道注入线性音量控制帧，无需任何第三方后台软件。
- **定向阻断耳机主动回连**：对已配置 `MAC` 的目标耳机，内核层会拦截耳机主动发起的回连请求（`HCI_Accept_Connection_Request` 改写为拒绝），防止其开盖自动连入锁死状态；**不影响鼠标、键盘及其他任何蓝牙设备**。
- **使用方式**：平时开盖耳机不会抢连电脑；需要在 Mac 上使用时，在右上角蓝牙菜单**手动点击一次连接，断开后再连接**由 macOS 主动发起连接即可直接获得真硬件 DAC 线性音量。

### 添加新的耳机匹配组合
暂时阻断了华强北自动连接，暂时不想修
打开 `MTKallBluetooth.kext/Contents/Info.plist`，找到你网卡对应的 `IOKitPersonalities` 节点下的 `AirPodsVolumeFix -> Identities` 字典（最多支持 **16 组**），按下面格式新增一项并填入耳机的蓝牙 MAC 地址即可：

```xml
<key>AirPodsVolumeFix</key>
<dict>
	<key>Enabled</key>
	<true/>
	<key>AutoScan</key>
	<true/>
	<key>MatchByIdentity</key>
	<false/>
	<key>Identities</key>
	<dict>
		<key>cc ultimate</key>
		<dict>
			<key>MAC</key>
			<string>07:11:34:00:63:93</string>
			<key>Name</key>
			<string>cc ultimate</string>
			<key>VendorID</key>
			<integer>76</integer>
			<key>ProductID</key>
			<integer>8212</integer>
		</dict>
		<key>My AirPods 2</key>
		<dict>
			<key>MAC</key>
			<string>AA:BB:CC:DD:EE:FF</string>
			<key>Name</key>
			<string>My AirPods 2</string>
			<key>VendorID</key>
			<integer>76</integer>
			<key>ProductID</key>
			<integer>8212</integer>
		</dict>
	</dict>
</dict>
