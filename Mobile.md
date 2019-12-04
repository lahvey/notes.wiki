## Charles
### On Mac
* Proxy → Proxy Settings → Port: 8888 & `Enable transparent HTTP proxying`
* Proxy → SSL Proxying Settings → Enable → Add Host: * & Port: *
* Help → SSL Proxying → Install Charles Root Certificate → Search "Charles" in Keychain → Get Info → Trust → Always Trust

### On Android
0. **Set Lock screen & password**
1. Connect to Charles via http proxy
2. Visit http://ssl.charles/
3. Download `downloadfile.crt`
4. WIFI Setting → Advanced settings → Install certificates -> Select `downloadfile.crt` to install
5. `No certificate to install` - Use Chrome to download certificate and install
6. `键入凭据存储的密码` - 设置锁屏密码后再试

### On iOS
1. Connect to Charles via http proxy
2. Open Safari, go to http://chls.pro/ssl
3. Go to Settings -> Profile Downloaded, Install
4. Go to Settings -> General -> About -> Certificate Trust Settings -> Enable Full Trust

### Reference
* [charlesproxy](https://www.charlesproxy.com/documentation/proxying/ssl-proxying/)

## Wechat

### TBS Debug
Send to Wechat:
* http://debugx5.qq.com
* 信息 => 打开TBS内核Inspector调试功能
* http://debugtbs.qq.com

Connect with USB & Enable `Transfer files`
* Chorme open `chrome://inspect/#devices`

vConsole
* https://github.com/Tencent/vConsole
* https://github.com/liriliri/eruda
* https://github.com/wuchangming/spy-debugger