## Table of Contents

- [Table of Contents](#table-of-contents)
- [Runtime environment](#runtime-environment)
- [Get the source code](#get-the-source-code)
- [Installing dependencies and running them](#installing-dependencies-and-running-them)
- [Modifying configuration files](#modifying-configuration-files)

## Runtime environment

The application has only been tested on Node 12+ environments, and compatibility with older versions of Node is not guaranteed.

## Get the source code

You can get the most recent source code by [Clone](https://github.com/Lifeni/status-page.git) or by directly downloading the [zip file](https://github.com/Lifeni/status-page/archive/main.zip) You can get the most recent source code.

It is also recommended to download the latest source code from [Release](https://github.com/Lifeni/status-page/releases), which is usually more stable.

## Installing dependencies and running them

It is recommended to use Yarn for installation.

```shell
cd status-page
yarn
```

After the installation of the dependencies is complete you can build and start the application. Since the application uses server-side rendering, you need to use a port to start the service.

The default port is 3000.

```shell
yarn build
yarn start
```

After that, open [http://localhost:3000](http://localhost:3000) and you can view the page.

## Modifying configuration files

You can change the configuration to your own by modifying `config.ts` in the project root directory, which requires a rebuild of the application to take effect.

Or you can also modify the application configuration by modifying the environment variables, which will not be detailed here.