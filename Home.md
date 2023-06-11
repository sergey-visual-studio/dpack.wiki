### Environment Setup

- Install Visual Studio 2019 v16.3 or older, Community edition should work fine. Make sure to pick _".NET desktop development"_ and _"Visual Studio extension development"_ workloads, as well as _".NET 4.6.1 SDK"_ and _".NET 4.6.1 targeting pack"_ components
- Clone repository
- Load DPackRx solution and restore NuGet packages
- Rebuild All at least once
- Run with or without Debugger at least once in order to have Experimental instance of Visual Studio register DPack Rx package
- If DPack Rx menu items are available in the Tools menu then registration was successful

### Make up of DPack Rx

- Targeted Visual Studio versions: _2019_ and _2022_
- Targeted .NET version: _4.6.1_
- Targeted Visual Studio development environment version: _2019_ and _2022_
- UI technology used: _WPF_
- Dependency Injection library used: [LightInject](https://www.lightinject.net)

### Test Coverage

- DPack Rx is setup with extensive test coverage using [NUing](https://nunit.org) and [Moq](https://github.com/Moq/moq4/wiki/Quickstart) libraries
- Any direct access to Visual Studio SDK or DTE extensibility, aka extensibility services, is isolated behind separate services. Those services are assumed to be untestable
- All non-extensibility services have test coverage in place, excluding the UI
