
# 错误 Error: ENOENT: no such file or directory prebuilt\path.txt
`PS C:\odin\browser-laptop-master> yarn start`

```
yarn run v1.7.0
$ node ./tools/start.js --user-data-dir-name=brave-development --enable-logging --v=0 --enable-extension-activity-logging --enable-sandbox-logging --enable-dcheck
fs.js:646
  return binding.open(pathModule._makeLong(path), stringToFlags(flags), mode);
                 ^

Error: ENOENT: no such file or directory, open 'C:\odin\browser-laptop-master\node_modules\electron-prebuilt\path.txt'
    at Object.fs.openSync (fs.js:646:18)
    at Object.fs.readFileSync (fs.js:551:33)
    at Object.<anonymous> (C:\odin\browser-laptop-master\node_modules\electron-prebuilt\index.js:4:42)
    at Module._compile (module.js:652:30)
    at Object.Module._extensions..js (module.js:663:10)
    at Module.load (module.js:565:32)
    at tryModuleLoad (module.js:505:12)
    at Function.Module._load (module.js:497:3)
    at Module.require (module.js:596:17)
    at require (internal/module.js:11:18)
process exited with code 1
error Command failed with exit code 1.
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.
```

# 解决办法
` npm install node-abi`

```
then
 这个目录.\browser-laptop-master\node_modules\electron-prebuilt 回生成相关的path文件及dist目录
finally
```
`yarn install`

```
你已经成仙了
```