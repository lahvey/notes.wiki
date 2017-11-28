### [Npm, Bower, Git, and Bash Proxy Configurations](http://digitaldrummerj.me/proxy-configurations/)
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
* npm config set registry https://registry.npmjs.org/
* npm config set registry https://registry.npm.taobao.org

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
```
### Issues
* When using jshint & bluebird, it throws `Redefinition of 'Promise'`
```js
"predef": [ "-Promise" ]
```
* [wechat shakearound](http://mp.weixin.qq.com/wiki/3/9fe34e4bfdc162ff173d85d98dc06db3.html) js file must be included in body but not head, because it uses document.body which is not set in head.

### Tips
* get request url
```js
var fullUrl = req.protocol + '://' + req.get('Host') + req.originalUrl;
```

### Profiling
* `node --prof` [visualization tool](https://v8.googlecode.com/svn/branches/bleeding_edge/tools/profviz/profviz.html)
* chrome://tracing/

### SailsJS
```js
sails.config.views.locals = {
  title: 'site title',
  keywords: 'site keywords',
  description: 'site description'
}
```
* Waterline model promise method like save() must be followed with then(), otherwise it will not be executed.

### Sequelize
* If model definition uses another Sequelize module(required from another space), the type system will corrupt, such as losing jsonb constructor.

```js
// where example
sequelize.where(sequelize.literal('jsonb_typeof(field->\'value\')'), '=', 'string')
sequelize.where(sequelize.literal('field'), '?', 'property')
sequelize.where(sequelize.fn('length', sequelize.literal('"user"#>>\'{contact,phone}\'')), { $eq: 11 })
```