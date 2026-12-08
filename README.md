# EasyModbusTCP.NET

EasyModbusTCP.NET is a .NET client/server library for Modbus TCP, Modbus UDP, and Modbus RTU.

## Install

For .NET Framework projects, install [EasyModbusTCP from NuGet](https://www.nuget.org/packages/EasyModbusTCP/) using the Visual Studio Package Manager Console:

```powershell
Install-Package EasyModbusTCP
```

The NuGet package targets .NET Framework 4.0. For the .NET 5 and .NET 6 source projects, see [EasyModbus_NET5](EasyModbus_NET5/) and [EasyModbus_Net60](EasyModbus_Net60/). Legacy DLL downloads are also available on [SourceForge](https://sourceforge.net/projects/easymodbustcp/files/).

## Quick start: read holding registers over TCP

Start a Modbus TCP test server on your own machine at `127.0.0.1:502`, or change the address and port to match your test setup. The example only reads values.

```csharp
using System;
using EasyModbus;

class Program
{
    static void Main()
    {
        var client = new ModbusClient("127.0.0.1", 502);
        client.Connect();
        try
        {
            int[] values = client.ReadHoldingRegisters(0, 2);
            Console.WriteLine("{0}, {1}", values[0], values[1]);
        }
        finally
        {
            client.Disconnect();
        }
    }
}
```

- **Register addresses:** EasyModbus takes a zero-based offset. If your device labels its first holding register `40001`, pass `0`, not `40001`. Check the device's register map for its addressing convention.
- **Unit ID:** Set `client.UnitIdentifier` to match the device, especially when connecting through a TCP-to-RTU gateway.
- **UDP or serial:** For UDP, set `client.UDPFlag = true` before connecting. For RTU, use the serial-port constructor (for example, `new ModbusClient("COM3")`) and match the device's baud rate, parity, stop bits, and unit ID.

## Examples and reference

- [Console example](ConsoleAppStd/Program.cs), [Windows Forms client example](EasyModbusClientExample/), and [server simulator](EasyModbusServerSimulator/).
- [Client methods](https://sourceforge.net/p/easymodbustcp/wiki/Methods%20ModbusClient/) and [client properties](https://sourceforge.net/p/easymodbustcp/wiki/Properties%20ModbusClient/) in the original project wiki.
- [Project wiki index](https://sourceforge.net/p/easymodbustcp/wiki/Home/) for server methods, properties, and events. This historical reference covers multiple releases and languages; check the source for your .NET version.
- Wayback Machine: [original site (June 2017)](https://web.archive.org/web/20170620222542/http://easymodbustcp.net/) and [original C# TCP example](https://web.archive.org/web/20170608230902/http://easymodbustcp.net/client-simple-read-and-write-operations). These are historical snapshots; the original sample also writes coils, so use it only with a test device.

## Supported function codes

- FC 1: Read Coils
- FC 2: Read Discrete Inputs
- FC 3: Read Holding Registers
- FC 4: Read Input Registers
- FC 5: Write Single Coil
- FC 6: Write Single Register
- FC 15: Write Multiple Coils
- FC 16: Write Multiple Registers
- FC 23: Read/Write Multiple Registers

## License

The license below applies to this repository. Historical website notices may refer to other versions or products.

Copyright (c) 2018-2020 Rossmann-Engineering
Permission is hereby granted, free of charge,
to any person obtaining a copy of this software
and associated documentation files (the "Software"),
to deal in the Software without restriction,
including without limitation the rights to use,
copy, modify, merge, publish, distribute, sublicense,
and/or sell copies of the Software, and to permit
persons to whom the Software is furnished to do so,
subject to the following conditions:

The above copyright notice and this permission
notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM,
DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE,
ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE
OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
