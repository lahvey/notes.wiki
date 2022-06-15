### [Npm, Bower, Git, and Bash Proxy Configurations](http://digitaldrummerj.me/proxy-configurations/)
* sudo apt-get install build-essential

### [Node Inspector](https://github.com/node-inspector)
* If not work, reinstall.
* node-debug
* node-debug $(which gulp)

### [NVM](https://github.com/creationix/nvm#listing-versions)
* https://github.com/creationix/nvm
* export NVM_NODEJS_ORG_MIRROR=https://npm.taobao.org/mirrors/node 

### NPM
* [publish modules](https://gist.github.com/coolaj86/1318304)
* `--` lets you pass arguments through to package scripts, such as `npm run grunt -- --version`
* [Shorthands](https://docs.npmjs.com/misc/config#shorthands-and-other-cli-niceties): `-S: --save`, `-D: --save-dev`
* npm --proxy http://username:password@proxy-server install

`.npmrc`
```ini
# registry=https://registry.npmjs.org/
registry=https://registry.npmmirror.com
disturl=https://registry.npmmirror.com/dist

canvas_binary_host_mirror=https://registry.npmmirror.com/-/binary/canvas/
sass_binary_site=https://registry.npmmirror.com/-/binary/node-sass
nodejs_org_mirror=https://registry.npmmirror.com/-/binary/node/
electron_mirror=https://registry.npmmirror.com/-/binary/electron/
electron_builder_binaries_mirror=https://registry.npmmirror.com/-/binary/electron-builder-binaries/
chromedriver_cdnurl=https://registry.npmmirror.com/-/binary/chromedriver/
operadriver_cdnurl=https://registry.npmmirror.com/-/binary/operadriver/
selenium_cdnurl=https://registry.npmmirror.com/-/binary/selenium/
node_inspector_cdnurl=https://registry.npmmirror.com/-/binary/node-inspector/
fsevents_binary_host_mirror=https://registry.npmmirror.com/-/binary/fsevents/
```
other binary see: https://registry.npmmirror.com/binary.html

### Bower
* Proxy
```js
{
  "proxy":"http://<user>:<password>@<host>:<port>",
  "https-proxy":"http://<user>:<password>@<host>:<port>"
}
```
* Show .bowerrc config `node -e "console.log(require('bower-config').read('.'))"`

### pm2.forever
```
$ crontab -e [-u <user>]
$ which forever
@reboot /usr/bin/forever start /root/node/index.js
$ crontab -l [-u <user>]
```
```shell
$ forever columns add dir
```
```shell
$ npm install pm2 -g --unsafe-perm
$ pm2 start app.js -x -- --prod
$ pm2 logs 0 --err
$ pm2 start app.js --cron "* 8 * * *" // restart at 8:00 every day
```

* Mac: `sudo env PATH=$PATH:/Users/lahvey/.nvm/versions/node/v8.9.0/bin /Users/lahvey/.nvm/versions/node/v8.9.0/lib/node_modules/pm2/bin/pm2 startup launchd -u lahvey --hp /Users/lahvey` => `launchctl load -w /Users/lahvey/Library/LaunchAgents/pm2.lahvey.plist`
* Mac: `Error: EPERM: operation not permitted, uv_cwd` => [Kill PM2 daemon (pm2 kill) and start pm2 daemon on another directory (e.g. cd ~ && pm2)](https://github.com/Unitech/pm2/issues/2057#issuecomment-204257301)

### Issues
* When using jshint & bluebird, it throws `Redefinition of 'Promise'`
```js
"predef": [ "-Promise" ]
```
* [wechat shakearound](http://mp.weixin.qq.com/wiki/3/9fe34e4bfdc162ff173d85d98dc06db3.html) js file must be included in body but not head, because it uses document.body which is not set in head.
* Run `npm cache clean --force` for error `Unexpected end of JSON input while parsing near '...z"},"engines":["node`
* CentOS install `canvas` fix:
```shell
> sudo yum install cairo cairo-devel cairomm-devel libjpeg-turbo-devel pango pango-devel pangomm pangomm-devel gcc-c++
> npm i canvas --build-from-source
```
* React component UI is not the same as demo, **first check if the package is the latest version from npm**.

### Tips
* get request url
```js
var fullUrl = req.protocol + '://' + req.get('Host') + req.originalUrl;
```

### Profiling
* `node --prof` [visualization tool](https://v8.googlecode.com/svn/branches/bleeding_edge/tools/profviz/profviz.html)
* chrome://tracing/

### Nest.js
* `@Query() query: QueryDto` - QueryDto should not be imported as type, otherwise Swagger will not generate type information.
* App can't start and exits without exception, mostly because the redis config is wrong. Check all the parameters where redis is used.

### [Sequelize](https://gist.github.com/lahvey/5134ebe39c6e0ddf2d5db4c505842f6c)
* If model definition uses another Sequelize module(required from another space), the type system will corrupt, such as losing jsonb constructor.

### ECharts
* `series.line.label.opacity` does not work when doing backend render, due to animation is set by default and [opacity is set to 0](https://github.com/apache/echarts/blob/790687df55a5dbe286e52cf182c0983938efd367/src/chart/line/LineView.ts#L1133) when animation starts.