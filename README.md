# EasyModbusTCP.NET - <a href="EasyModbusTCP.NET">www.EasyModbusTCP.NET</a>

Modbus TCP, Modbus UDP and Modbus RTU client/server library for .NET<br>
Industry approved!!<br>
Fast and secure access from PC or Embedded Systems to many PLC-Systems and other components for industry automation. <br>
Only a few lines of codes are needed to read or write data from or to a PLC. 

<h2><a href="http://www.easymodbustcp.net">Implementation Guide and Codesamples: www.easymodbustcp.net</a></h2>

Additional Software tools e.g. Modbus Server Simulator, makes software development fast and easy. 

Download Library (*.DLL) from NuGet or from: <a href="https://sourceforge.net/projects/easymodbustcp/files/latest/download" rel="nofollow"><img alt="Download EasyModbusTCP/UDP/RTU .NET" src="https://a.fsdn.com/con/app/sf-download-button"></a>



## .NET examples

These C# examples use zero-based Modbus addresses: an offset of `0` means the first item in the requested data area. Both examples read by default. Pass `--write-test-values` only with a simulator or an isolated test device and addresses reserved for testing.

### Modbus TCP client

Run a Modbus TCP simulator on `127.0.0.1:502`. This example reads coils and holding registers and can optionally write two coils.

```csharp
using System;
using EasyModbus;

class Program
{
    static void Main(string[] args)
    {
        var client = new ModbusClient("127.0.0.1", 502);
        client.Connect();
        try
        {
            if (Array.IndexOf(args, "--write-test-values") >= 0)
                client.WriteMultipleCoils(4, new[] { true, false });

            bool[] coils = client.ReadCoils(4, 2);
            int[] registers = client.ReadHoldingRegisters(0, 2);
            Console.WriteLine("Coils: {0}, {1}", coils[0], coils[1]);
            Console.WriteLine("Holding registers: {0}, {1}", registers[0], registers[1]);
        }
        finally
        {
            client.Disconnect();
        }
    }
}
```

[Original TCP example (archived)](https://web.archive.org/web/20170608230902/http://easymodbustcp.net/client-simple-read-and-write-operations)

### Modbus RTU client

Connect an isolated RTU test device over serial. Set the port name, unit ID, baud rate, parity, and stop bits to match the test setup. This example reads inputs, coils, and registers and can optionally write one coil and one holding register.

```csharp
using System;
using System.IO.Ports;
using EasyModbus;

class Program
{
    static void Main(string[] args)
    {
        var client = new ModbusClient("COM1")
        {
            UnitIdentifier = 1,
            Baudrate = 9600,
            Parity = Parity.Even,
            StopBits = StopBits.One
        };

        client.Connect();
        try
        {
            bool input = client.ReadDiscreteInputs(0, 1)[0];
            int inputRegister = client.ReadInputRegisters(9, 1)[0];
            Console.WriteLine("Discrete input: {0}; input register: {1}", input, inputRegister);

            if (Array.IndexOf(args, "--write-test-values") >= 0)
            {
                client.WriteSingleCoil(4, true);
                client.WriteSingleRegister(19, 4711);
            }

            bool coil = client.ReadCoils(4, 1)[0];
            int holdingRegister = client.ReadHoldingRegisters(19, 1)[0];
            Console.WriteLine("Coil: {0}; holding register: {1}", coil, holdingRegister);
        }
        finally
        {
            client.Disconnect();
        }
    }
}
```

[Original RTU example (archived)](https://web.archive.org/web/20170607002643/http://easymodbustcp.net/net-modbus-rtu-master-simple-read-and-write-operations) · [Client methods (archived)](https://web.archive.org/web/20170606235913/http://easymodbustcp.net/modbusclient-methods) · [Client properties (archived)](https://web.archive.org/web/20170507235416/http://easymodbustcp.net/modbusclient-properties)

Supported Function Codes:

- Read Coils (FC1)
- Read Discrete Inputs (FC2)
- Read Holding Registers (FC3)
- Read Input Registers (FC4)
- Write Single Coil (FC5)
- Write Single Register (FC6)
- Write Multiple Coils (FC15)
- Write Multiple Registers (FC16)
- Read/Write Multiple Registers (FC23)


Modbus TCP, Modbus UDP and Modbus RTU client/server library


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
