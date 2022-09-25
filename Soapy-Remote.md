Firstly please read the Soapy Remote instructions [here](https://github.com/pothosware/SoapyRemote/wiki)

In order to work properly Soapy Remote requires some parameters that you can specify as [user arguments](https://github.com/f4exb/sdrangel/blob/master/sdrgui/deviceuserargs.md) invoked from the [main menu](https://github.com/f4exb/sdrangel/tree/master/sdrgui#main-menu)

In this example this is what has to be specified with a RTL-SDR device with serial number `00000001`: `soapy=0,driver=remote,remote:driver=rtlsdr,serial=00000001`

For other devices you have to refer to the Soapy Remote documentation linked above.