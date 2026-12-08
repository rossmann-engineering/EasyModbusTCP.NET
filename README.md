# EasyModbusTCP.NET - <a href="EasyModbusTCP.NET">www.EasyModbusTCP.NET</a>

Modbus TCP, Modbus UDP and Modbus RTU client/server library for .NET<br>
Industry approved!!<br>
Fast and secure access from PC or Embedded Systems to many PLC-Systems and other components for industry automation. <br>
Only a few lines of codes are needed to read or write data from or to a PLC. 

<h2><a href="http://www.easymodbustcp.net">Implementation Guide and Codesamples: www.easymodbustcp.net</a></h2>

Additional Software tools e.g. Modbus Server Simulator, makes software development fast and easy. 

Download Library (*.DLL) from NuGet or from: <a href="https://sourceforge.net/projects/easymodbustcp/files/latest/download" rel="nofollow"><img alt="Download EasyModbusTCP/UDP/RTU .NET" src="https://a.fsdn.com/con/app/sf-download-button"></a>



## Table of contents

- [.NET examples](#net-examples)
  - [Modbus TCP client](#modbus-tcp-client)
  - [Modbus RTU client](#modbus-rtu-client)
- [Library documentation (.NET)](#library-documentation-net)
  - [ModbusClient: connection and configuration](#modbusclient-connection-and-configuration)
  - [ModbusClient: read and write methods](#modbusclient-read-and-write-methods)
  - [ModbusClient: register conversions](#modbusclient-register-conversions)
  - [ModbusServer: startup, data, and events](#modbusserver-startup-data-and-events)
- [Supported Function Codes](#supported-function-codes)
- [License](#license)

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

## Library documentation (.NET)

The `EasyModbus` namespace contains `ModbusClient` and `ModbusServer`. This reference follows the original project documentation and reflects the .NET Framework and .NET 6 source on `master`: [client](EasyModbus/ModbusClient.cs), [server](EasyModbus/ModbusServer.cs), [.NET 6 client](EasyModbus_Net60/ModbusClient.cs), and [.NET 6 server](EasyModbus_Net60/ModbusServer.cs).

### ModbusClient: connection and configuration

| API | Use |
| --- | --- |
| `ModbusClient()` | Configure the connection before calling `Connect()`. The initial network endpoint is `127.0.0.1:502`. |
| `ModbusClient(string ipAddress, int port)` | Set the network endpoint. TCP is the default; set `UDPFlag = true` for UDP before calling `Connect()`. |
| `ModbusClient(string serialPort)` | Select RTU and specify the serial port, for example `COM1`. |
| `Connect()`, `Connect(string ipAddress, int port)`, `Disconnect()` | Open the configured transport, connect to a specific TCP endpoint, or close the client connection. Use the parameterless overload for RTU or UDP. |
| `IPAddress`, `Port`, `UDPFlag` | Network endpoint and UDP selection. |
| `SerialPort`, `Baudrate`, `Parity`, `StopBits` | Serial settings. Defaults are 9600 baud, even parity, and one stop bit. Match the remote device. |
| `UnitIdentifier` | Unit ID included in requests; defaults to `1`. Match the RTU device or gateway configuration. |
| `ConnectionTimeout` | Timeout in milliseconds; defaults to `1000`. Set it before connecting. |
| `Connected`, `Available(int timeout)` | Local connection state and an ICMP ping to the configured IP address, respectively. Neither confirms a successful Modbus exchange. |
| `LogFileFilename` | Set the file used for diagnostic logging. |

The client exposes `ConnectedChanged`, `SendDataChanged`, and `ReceiveDataChanged`; each handler receives the client as an `object sender`. The client also exposes the `sendData` and `receiveData` byte buffers.

### ModbusClient: read and write methods

Client addresses are zero-based offsets within the selected data area. For example, when a device map calls its first holding register `40001`, use offset `0` with `ReadHoldingRegisters`.

| Function | Method | Return type |
| --- | --- | --- |
| FC 1 | `ReadCoils(int startingAddress, int quantity)` | `bool[]` |
| FC 2 | `ReadDiscreteInputs(int startingAddress, int quantity)` | `bool[]` |
| FC 3 | `ReadHoldingRegisters(int startingAddress, int quantity)` | `int[]` |
| FC 4 | `ReadInputRegisters(int startingAddress, int quantity)` | `int[]` |
| FC 5 | `WriteSingleCoil(int startingAddress, bool value)` | `void` |
| FC 6 | `WriteSingleRegister(int startingAddress, int value)` | `void` |
| FC 15 | `WriteMultipleCoils(int startingAddress, bool[] values)` | `void` |
| FC 16 | `WriteMultipleRegisters(int startingAddress, int[] values)` | `void` |
| FC 23 | `ReadWriteMultipleRegisters(int startingAddressRead, int quantityRead, int startingAddressWrite, int[] values)` | `int[]` |

For FC 23, the number of registers to write comes from `values.Length`; there is no separate write-quantity argument.

### ModbusClient: register conversions

| Value | Registers | Decode | Encode |
| --- | --- | --- | --- |
| 32-bit floating point (`float`) | 2 | `ConvertRegistersToFloat` | `ConvertFloatToRegisters` |
| 32-bit signed integer (`int`) | 2 | `ConvertRegistersToInt` | `ConvertIntToRegisters` |
| 64-bit signed integer (`long`) | 4 | `ConvertRegistersToLong` | `ConvertLongToRegisters` |
| 64-bit floating point (`double`) | 4 | `ConvertRegistersToDouble` | `ConvertDoubleToRegisters` |

The numeric helpers are static. They use low-word-first order by default. Pass `ModbusClient.RegisterOrder.HighLow` for high-word-first devices; `LowHigh` selects low-word-first explicitly. Use two registers for a `float`, not for a `double`.

For text, use `ConvertStringToRegisters(string stringToConvert)` and `ConvertRegistersToString(int[] registers, int offset, int stringLength)`. The offset is measured in registers and the length in bytes. Check the device's byte layout and encoding; encoding uses ASCII, while decoding uses the runtime's default encoding and copies complete two-byte register pairs.

### ModbusServer: startup, data, and events

| API | Use |
| --- | --- |
| `Listen()`, `StopListening()` | Start the listener on a background thread and stop it. Configure the transport before starting. |
| `Port`, `LocalIPAddress` | TCP listen port (default `502`) and bind address (default `IPAddress.Any`). Set the bind address before starting; use loopback for local-only tests. `Port` also applies to UDP. |
| `UDPFlag` | Select UDP instead of TCP when serial mode is off. |
| `SerialPort`, `SerialFlag`, `Baudrate`, `Parity`, `StopBits`, `UnitIdentifier` | Configure RTU. Assigning a non-null serial port selects serial mode. Serial mode takes precedence over UDP. |
| `coils`, `discreteInputs` | Indexable bit stores; elements are `bool`. |
| `holdingRegisters`, `inputRegisters` | Indexable register stores; elements are `short` (`Int16`). |
| `NumberOfConnections`, `ModbusLogData` | TCP client count and recent protocol records. |
| `FunctionCode*Disabled` flags | Disable individual supported function codes (1, 2, 3, 4, 5, 6, 15, 16, 23). |
| `LogFileFilename` | Set the file used for diagnostic logging. |

**Server indexing:** A request with client offset `0` maps to index `1` in the corresponding server data store. For example, `server.holdingRegisters[1]` is the first holding register returned by a client read at offset `0`. The server stores are indexable objects, not raw arrays.

| Event | Handler arguments | When it fires |
| --- | --- | --- |
| `CoilsChanged` | `int coil, int numberOfCoils` | A Modbus request writes coils. |
| `HoldingRegistersChanged` | `int register, int numberOfRegisters` | A Modbus request writes holding registers. |
| `NumberOfConnectedClientsChanged` | None | The TCP client count changes. |
| `LogDataChanged` | None | The server updates its protocol log. |

The first index reported by a write event follows the server's one-based indexing. Assigning values directly through the data-store indexers does not raise those write events.

Original references: [client methods](https://web.archive.org/web/20170606235913/http://easymodbustcp.net/modbusclient-methods), [client properties](https://web.archive.org/web/20170507235416/http://easymodbustcp.net/modbusclient-properties), [server methods](https://sourceforge.net/p/easymodbustcp/wiki/Methods%20ModbusServer/), [server properties](https://sourceforge.net/p/easymodbustcp/wiki/Properties%20ModbusServer/), and [server events](https://sourceforge.net/p/easymodbustcp/wiki/Events%20ModbusServer/).

## Supported Function Codes:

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


## License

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
