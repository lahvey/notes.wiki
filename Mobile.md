## Charles
### On Mac
* Proxy → Proxy Settings → Port: 8888 & `Enable transparent HTTP proxying`
* Proxy → SSL Proxying Settings → Enable → Add Host: * & Port: *
* Help → SSL Proxying → Install Charles Root Certificate → Search "Charles" in Keychain → Get Info → Trust → Always Trust

### On Android
1. Connect to Charles via http proxy
2. Visit http://ssl.charles/
3. Download `downloadfile.crt`
4. WIFI Setting → Advanced settings → Install certificates -> Select `downloadfile.crt` to install
5. `No certificate to install` - Use Chrome to download certificate and install

### On iOS
1. Connect to Charles via http proxy
2. Visit http://ssl.charles/
3. Install

### Reference
* [charlesproxy](https://www.charlesproxy.com/documentation/proxying/ssl-proxying/)
