# Installation
- [Simple](https://github.com/node-inspector/node-inspector/wiki/_new#simple) &nbsp; &nbsp; &nbsp; &nbsp; `npm i -g node-inspector`
- [Unix root](https://github.com/node-inspector/node-inspector/wiki/_new#unix-root) &nbsp; &nbsp; `npm i -g node-inspector --unsafe-perm`
- [Multi node versions]()

## Simple
```
npm i -g node-inspector
```
This is most simple installation. It installs Node Inspector globally for your current node version.

Node Inspector has some C++ modules, which should be builded during installation for target architecture and node version. There is prebuilt binaries for `linux`, `darwin` and `win32`  stored at Amazon S3 for latest node versions.
This binaries will be installed automatically with help of [node-pre-gyp](https://github.com/mapbox/node-pre-gyp).

If there is no prebuilt binaries for your platform or node version, then Node Inspector will try to build them on the fly. This process requires installed [node-gyp](https://github.com/nodejs/node-gyp) module (this is a part of preinstalled node modules - like npm). Please check `node-gyp` [Install article](https://github.com/nodejs/node-gyp#installation) to be sure that your machine is ready for build.

## Unix root
```
npm i -g node-inspector --unsafe-perm
```
On unix based systems if you try to install Node Inspector from root user, you can see same error in npm-error.log:
```
gyp WARN EACCES user "root" does not have permission to access the dev dir ...
```
Read more about this flag in [npm](https://docs.npmjs.com/misc/config#unsafe-perm)

## Multi node versions
If you use 