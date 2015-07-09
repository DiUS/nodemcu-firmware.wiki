# **NodeMCU API Instruction** #

###version 0.9.5 build 2015-02-13


##INDEX
 - [Change Log](https://github.com/nodemcu/nodemcu-firmware/wiki)
 - [New GPIO Map](#new_gpio_map)
 - [Old GPIO Map](#old_gpio_map)

###node module
 - [node.restart()](#noderestart)
 - [node.dsleep()](#nodedsleep)
 - [node.info()](#nodeinfo)
 - [node.chipid()](#nodechipid)
 - [node.flashid()](#nodeflashid)
 - [node.heap()](#nodeheap)
 - [node.key()](#nodekey) --deprecated
 - [node.led()](#nodeled) --deprecated
 - [node.input()](#nodeinput)
 - [node.output()](#nodeoutput)
 - [node.readvdd33()](#nodereadvdd33) --deprecated, moved to adc.readvdd33()
 - [node.compile()](#nodecompile)
 - [node.setcpufreq()](#nodesetcpufreq)
 - [node.restore()](#noderestore) --Added on 07/04/2015

###file module
 - [file.remove()](#fileremove)
 - [file.open()](#fileopen)
 - [file.close()](#fileclose)
 - [file.readline()](#filereadline)
 - [file.writeline()](#filewriteline)
 - [file.read()](#fileread)
 - [file.write()](#filewrite)
 - [file.flush()](#fileflush)
 - [file.seek()](#fileseek)
 - [file.list()](#filelist)
 - [file.format()](#fileformat)
 - [file.rename()](#filerename)
 - [file.fsinfo()](#filefsinfo)

###wifi module
 - [wifi.setmode()](#wifisetmode)
 - [wifi.getmode()](#wifigetmode)
 - [wifi.getchannel()](#wifigetchannel) --Added on 06/16/2015
 - [wifi.setphymode()](#wifisetphymode) --Added on 06/16/2015
 - [wifi.getphymode()](#wifigetphymode) --Added on 06/16/2015
 - [wifi.startsmart()](#wifistartsmart)
 - [wifi.stopsmart()](#wifistopsmart)
 - [wifi.sleeptype()](#wifisleeptype)

###wifi.sta sub-module
 - [wifi.sta.getconfig()](#wifistagetconfig) --Added on 06/16/2015
 - [wifi.sta.config()](#wifistaconfig) --Updated on 06/16/2015
 - [wifi.sta.connect()](#wifistaconnect)
 - [wifi.sta.disconnect()](#wifistadisconnect)
 - [wifi.sta.autoconnect()](#wifistaautoconnect)
 - [wifi.sta.getip()](#wifistagetip)
 - [wifi.sta.setip()](#wifistasetip)
 - [wifi.sta.getmac()](#wifistagetmac) --Updated on 06/16/2015
 - [wifi.sta.setmac()](#wifistasetmac) --Updated on 06/16/2015
 - [wifi.sta.getap()](#wifistagetap) --Updated on 06/16/2015
 - [wifi.sta.status()](#wifistastatus)
 - [wifi.sta.getbroadcast()](#wifistagetbroadcast)
 
###wifi.ap sub-module
 - [wifi.ap.config()](#wifiapconfig)
 - [wifi.ap.getip()](#wifiapgetip)
 - [wifi.ap.setip()](#wifiapsetip)
 - [wifi.ap.getmac()](#wifiapgetmac)
 - [wifi.ap.setmac()](#wifiapsetmac) --Updated on 06/16/2015
 - [wifi.ap.getbroadcast()](#wifiapgetbroadcast)

###timer module
 - [tmr.delay()](#tmrdelay)
 - [tmr.now()](#tmrnow)
 - [tmr.alarm()](#tmralarm)
 - [tmr.stop()](#tmrstop)
 - [tmr.wdclr()](#tmrwdclr)
 - [tmr.time()](#tmrtime)

###gpio module
 - [gpio.mode()](#gpiomode)
 - [gpio.read()](#gpioread)
 - [gpio.write()](#gpiowrite)
 - [gpio.trig()](#gpiotrig)

###pwm module
- [pwm.setup()](#pwmsetup)
- [pwm.close()](#pwmclose)
- [pwm.start()](#pwmstart)
- [pwm.stop()](#pwmstop)
- [pwm.setclock()](#pwmsetclock)
- [pwm.getclock()](#pwmgetclock)
- [pwm.setduty()](#pwmsetduty)
- [pwm.getduty()](#pwmgetduty)

###net module
 - [net.createServer()](#netcreateserver)
 - [net.createConnection()](#netcreateconnection)

###net.server sub-module
 - [net.server:listen()](#netserverlisten)
 - [net.server:close()](#netserverclose)

###net.socket sub-module
 - [net.socket:connect()](#netsocketconnect)
 - [net.socket:send()](#netsocketsend)
 - [net.socket:on()](#netsocketon)
 - [net.socket:close()](#netsocketclose)
 - [net.socket:dns()](#netsocketdns)

###i2c module
 - [i2c.setup()](#i2csetup)
 - [i2c.start()](#i2cstart)
 - [i2c.stop()](#i2cstop)
 - [i2c.address()](#i2caddress)
 - [i2c.write()](#i2cwrite)
 - [i2c.read()](#i2cread)

###adc module
 - [adc.read()](#adcread)
 - [adc.readvdd33()](#adcreadvdd33)

###uart module
 - [uart.setup()](#uartsetup)
 - [uart.on()](#uarton)
 - [uart.write()](#uartwrite)

###1-wire module
 - [ow.setup()](#owsetup)
 - [ow.reset()](#owreset)
 - [ow.skip()](#owskip)
 - [ow.select()](#owselect)
 - [ow.write()](#owwrite)
 - [ow.write_bytes()](#owwritebytes)
 - [ow.read()](#owread)
 - [ow.read_bytes()](#owreadbytes)
 - [ow.depower()](#owdepower)
 - [ow.reset_search()](#owresetsearch)
 - [ow.target_search()](#owtargetsearch)
 - [ow.search()](#owsearch)
 - [ow.crc8()](#owcrc8)
 - [ow.check_crc16()](#owcheckcrc16)
 - [ow.crc16()](#owcrc16)

###bit module
 - [bit.bnot()](#bitbnot)
 - [bit.band()](#bitband)
 - [bit.bor()](#bitbor)
 - [bit.bxor()](#bitbxor)
 - [bit.lshift()](#bitlshift)
 - [bit.rshift()](#bitrshift)
 - [bit.arshift()](#bitarshift)
 - [bit.bit()](#bitbit)
 - [bit.set()](#bitset)
 - [bit.clear()](#bitclear)
 - [bit.isset()](#bitisset)
 - [bit.isclear()](#bitisclear)

###spi module
 - [spi.setup()](#spisetup)
 - [spi.send()](#spisend)
 - [spi.recv()](#spirecv)

###mqtt module
 - [mqtt.Client()](#mqttclient)

###mqtt.client sub-module
 - [mqtt.client:lwt()](#mqttclientlwt)
 - [mqtt.client:connect()](#mqttclientconnect)
 - [mqtt.client:close()](#mqttclientclose)
 - [mqtt.client:publish()](#mqttclientpublish)
 - [mqtt.client:subscribe()](#mqttclientsubscribe)
 - [mqtt.client:on()](#mqttclienton)

###WS2812 module
 - [ws2812.writergb()](#ws2812_writergb)

###cjson module
 - [cjson.encode()](#cjson_encode)
 - [cjson.decode()](#cjson_decode)

###crypto module
  - [crypto.hash()](#crypto_hash)
  - [crypto.hmac()](#crypto_hmac)
  - [crypto.mask()](#crypto_mask)
  - [crypto.toHex()](#crypto_tohex)
  - [crypto.toBase64()](#crypto_tobase64)

###u8g module
- [u8g.ssd1306_128x64_i2c()](#u8g_ssd1306_128x64_i2c)
- [u8g.ssd1306_128x64_spi()](#u8g_ssd1306_128x64_spi)
- [u8g.pcd8544_84x48()](#u8g.pcd8544_84x48)

###u8g.disp sub-module
- [u8g.disp:begin()](https://code.google.com/p/u8glib/wiki/userreference#begin)
- [u8g.disp:drawBitmap()](#u8gdisp_drawBitmap)
- [u8g.disp:drawBox()](https://code.google.com/p/u8glib/wiki/userreference#drawBox)
- [u8g.disp:drawCircle()](https://code.google.com/p/u8glib/wiki/userreference#drawCircle)
- [u8g.disp:drawDisc()](https://code.google.com/p/u8glib/wiki/userreference#drawDisc)
- [u8g.disp:drawEllipse()](https://code.google.com/p/u8glib/wiki/userreference#drawEllipse)
- [u8g.disp:drawFilledEllipse()](https://code.google.com/p/u8glib/wiki/userreference#drawFilledEllipse)
- [u8g.disp:drawFrame()](https://code.google.com/p/u8glib/wiki/userreference#drawFrame)
- [u8g.disp:drawHLine()](https://code.google.com/p/u8glib/wiki/userreference#drawHLine)
- [u8g.disp:drawLine()](https://code.google.com/p/u8glib/wiki/userreference#drawLine)
- [u8g.disp:drawPixel()](https://code.google.com/p/u8glib/wiki/userreference#drawPixel)
- [u8g.disp:drawRBox()](https://code.google.com/p/u8glib/wiki/userreference#drawRBox)
- [u8g.disp:drawRFrame()](https://code.google.com/p/u8glib/wiki/userreference#drawRFrame)
- [u8g.disp:drawStr()](https://code.google.com/p/u8glib/wiki/userreference#drawStr)
- [u8g.disp:drawStr90()](https://code.google.com/p/u8glib/wiki/userreference#drawStr90)
- [u8g.disp:drawStr180()](https://code.google.com/p/u8glib/wiki/userreference#drawStr180)
- [u8g.disp:drawStr270()](https://code.google.com/p/u8glib/wiki/userreference#drawStr270)
- [u8g.disp:drawTriangle()](https://code.google.com/p/u8glib/wiki/userreference#drawTriangle)
- [u8g.disp:drawVLine()](https://code.google.com/p/u8glib/wiki/userreference#drawVLine)
- [u8g.disp:drawXBM()](#u8gdisp_drawXBM)
- [u8g.disp:firstPage()](https://code.google.com/p/u8glib/wiki/userreference#firstPage)
- [u8g.disp:getColorIndex()](https://code.google.com/p/u8glib/wiki/userreference#getColorIndex)
- [u8g.disp:getFontAscent()](https://code.google.com/p/u8glib/wiki/userreference#getFontAscent)
- [u8g.disp:getFontDescent()](https://code.google.com/p/u8glib/wiki/userreference#getFontDescent)
- [u8g.disp:getFontLineSpacing()](https://code.google.com/p/u8glib/wiki/userreference#getFontLineSpacing)
- [u8g.disp:getHeight()](https://code.google.com/p/u8glib/wiki/userreference#getHeight)
- [u8g.disp:getMode()](https://code.google.com/p/u8glib/wiki/userreference#getMode)
- [u8g.disp:getWidth()](https://code.google.com/p/u8glib/wiki/userreference#getWidth)
- [u8g.disp:getStrWidth()](https://code.google.com/p/u8glib/wiki/userreference#getStrWidth)
- [u8g.disp:nextPage()](https://code.google.com/p/u8glib/wiki/userreference#nextPage)
- [u8g.disp:setColorIndex()](https://code.google.com/p/u8glib/wiki/userreference#setColorIndex)
- [u8g.disp:setDefaultBackgroundColor()](https://code.google.com/p/u8glib/wiki/userreference#setDefaultBackgroundColor)
- [u8g.disp:setDefaultForegroundColor()](https://code.google.com/p/u8glib/wiki/userreference#setDefaultForegroundColor)
- [u8g.disp:setFont()](#u8gdisp_setFont)
- [u8g.disp:setFontLineSpacingFactor()](https://code.google.com/p/u8glib/wiki/userreference#setFontLineSpacingFactor)
- [u8g.disp:setFontPosBaseline()](https://code.google.com/p/u8glib/wiki/userreference#setFontPosBaseline)
- [u8g.disp:setFontPosBottom()](https://code.google.com/p/u8glib/wiki/userreference#setFontPosBottom)
- [u8g.disp:setFontPosCenter()](https://code.google.com/p/u8glib/wiki/userreference#setFontPosCenter)
- [u8g.disp:setFontPosTop()](https://code.google.com/p/u8glib/wiki/userreference#setFontPosTop)
- [u8g.disp:setFontRefHeightAll()](https://code.google.com/p/u8glib/wiki/userreference#setFontRefHeightAll)
- [u8g.disp:setFontRefHeightExtendedText()](https://code.google.com/p/u8glib/wiki/userreference#setFontRefHeightExtendedText)
- [u8g.disp:setFontRefHeightText()](https://code.google.com/p/u8glib/wiki/userreference#setFontRefHeightText)
- [u8g.disp:setRot90()](https://code.google.com/p/u8glib/wiki/userreference#setRot90)
- [u8g.disp:setRot180()](https://code.google.com/p/u8glib/wiki/userreference#setRot180)
- [u8g.disp:setRot270()](https://code.google.com/p/u8glib/wiki/userreference#setRot270)
- [u8g.disp:setScale2x2()](https://code.google.com/p/u8glib/wiki/userreference#setScale2x2)
- [u8g.disp:sleepOn()](https://code.google.com/p/u8glib/wiki/userreference#sleepOn)
- [u8g.disp:sleepOff()](https://code.google.com/p/u8glib/wiki/userreference#sleepOff)
- [u8g.disp:undoRotation()](https://code.google.com/p/u8glib/wiki/userreference#undoRotation)
- [u8g.disp:undoScale()](https://code.google.com/p/u8glib/wiki/userreference#undoScale)

###dht module
 - [dht.read()](#dhtread)
 - [dht.read11()](#dhtread11)
 - [dht.readxx()](#dhtreadxx)

**-**[Back to Index](#index)

# Summary
- Easy to access wireless router
- Based on Lua 5.1.4, Developers are supposed to have experience with Lua Program language.
- Event-Drive programming modal.
- Build-in file, timer, pwm, i2c, net, gpio, wifi, uart, adc module.
- Serial Port BaudRate:9600
- Re-mapped GPIO pin, use the index to program gpio, i2c, pwm.
- GPIO Map Table:

##GPIO NEW TABLE ( Build 20141219 and later)

##new_gpio_map

| IO index | ESP8266 pin | IO index | ESP8266 pin |
|---------:|:------------|---------:|:------------|
|    0 [*] | GPIO16      |        7 | GPIO13      |        
|        1 | GPIO5       |        8 | GPIO15      |
|        2 | GPIO4       |        9 | GPIO3       |
|        3 | GPIO0       |       10 | GPIO1       |
|        4 | GPIO2       |       11 | GPIO9       |
|        5 | GPIO14      |       12 | GPIO10      |
|        6 | GPIO12      |          |             |


** [*] D0(GPIO16) can only be used as gpio read/write. no interrupt supported. no pwm/i2c/ow supported. **

####Example
   
```lua
      gpio = {[0]=3,[1]=10,[2]=4,[3]=9,[4]=1,[5]=2,[10]=12,[12]=6,[14]=5,[15]=8,[16]=0}

      pin = gpio[2] -- connect the signal wire to pin 4
```

**-**[Back to Index](#index)

##GPIO OLD TABLE (Before build 20141212)

##old_gpio_map
| IO index | ESP8266 pin | IO index | ESP8266 pin |
|---------:|:------------|---------:|:------------|
|        0 | GPIO12      |        6 | GPIO9       |
|        1 | GPIO13      |        7 | GPIO10      |
|        2 | GPIO14      |        8 | GPIO0       |
|        3 | GPIO15      |        9 | GPIO2       |
|        4 | GPIO3       |       10 | GPIO4       |
|        5 | GPIO1       |       11 | GPIO5       |
  
**-**[Back to Index](#index)

#Burn/Flash Firmware
###Address

nodemcu_512k.bin: 0x00000<br />
See NodeMCU flash tool:<br />
[nodemcu-flasher](https://github.com/nodemcu/nodemcu-flasher)



#node module

<a id="noderestart"></a>
## node.restart()
####Description
restart the chip.

####Syntax
node.restart()

####Parameters
 - `nil`

####Returns
 - `nil`

####Example
   
```lua
    node.restart();
```

####See also
 - [Back to Index](#index)

<a id="nodedsleep"></a>
## node.dsleep()
####Description
Enter deep sleep mode, wake up when timed out.

####Syntax
`node.dsleep(us, option)`

**Note:** This function can only be used in the condition that esp8266 PIN32(RST) and PIN8(XPD_DCDC aka GPIO16) are connected together. Using sleep(0) will set no wake up timer, connect a GPIO to pin RST, the chip will wake up by a falling-edge on pin RST.<br />
option=0, init data byte 108 is valuable;<br />
option>0, init data byte 108 is valueless.<br />
More details as follows:<br />
0, RF_CAL or not after deep-sleep wake up, depends on init data byte 108.<br />
1, RF_CAL after deep-sleep wake up, there will belarge current.<br />
2, no RF_CAL after deep-sleep wake up, there will only be small current.<br />
4, disable RF after deep-sleep wake up, just like modem sleep, there will be the smallest current.

####Parameters
 - `us`: number(Integer) or nil, sleep time in micro second. If us = 0, it will sleep forever. If us = nil, will not set sleep time.

 - `option`: number(Integer) or nil. If option = nil, it will use last alive setting as default option.

####Returns
- `nil`

####Example

```lua
    --do nothing
    node.dsleep()
    --sleep μs
    node.dsleep(1000000)
    --set sleep option, then sleep μs
    node.dsleep(1000000, 4)
    --set sleep option only
    node.dsleep(nil,4)
```

####See also
**-** [Back to Index](#index)

<a id="nodeinfo"></a>
## node.info()
####Description
return NodeMCU version, chipid, flashid, flash size, flash mode, flash speed.

####Syntax
`node.info()`

####Parameters
 - `nil`

####Returns
 - `majorVer` (number)
 - `minorVer` (number)
 - `devVer` (number)
 - `chipid` (number)
 - `flashid` (number)
 - `flashsize` (number)
 - `flashmode` (number)
 - `flashspeed` (number)

####Example

```lua
    majorVer, minorVer, devVer, chipid, flashid, flashsize, flashmode, flashspeed = node.info();
    print("NodeMCU "..majorVer.."."..minorVer.."."..devVer)
```

####See also
**-** [Back to Index](#index)

<a id="nodechipid"></a>
## node.chipid()
####Description
return chip ID

####Syntax
node.chipid()

####Parameters
nil

####Returns
number:chip ID

####Example

```lua
    id = node.chipid();
```

####See also
**-** [Back to Index](#index)

<a id="nodeflashid"></a>
## node.flashid()
####Description
return flashid ID

####Syntax
node.flashid()

####Parameters
nil

####Returns
number:flash ID

####Example

```lua
    flashid = node.flashid();
```

####See also
**-** [Back to Index](#index)

<a id="nodeheap"></a>
## node.heap()
####Description
return the remain HEAP size in bytes

####Syntax
node.heap()

####Parameters
nil

####Returns
number: system heap size left in bytes

####Example

```lua
    heap_size = node.heap();
```

####See also
**-** [Back to Index](#index)

<a id="nodekey"></a>
## node.key()
####Description
define button function, button is connected to GPIO16.

####Syntax
node.key(type, function())

####Parameters
type: type is either string "long" or "short". long: press the key for 3 seconds, short: press shortly(less than 3 seconds)<br />
function(): user defined function which is called when key is pressed. If nil, cancling the user defined function.<br />
Default function: long: change LED blinking rate,  short: reset chip

####Returns
nil

####Example    
```lua
    node.key("long", function() print('hello world') end)
```

####See also
**-** [node.led](#nodeled)

**-** [Back to Index](#index)

<a id="nodeled"></a>
## node.led()
####Description
setup the on/off time for led, which connected to GPIO16, multiplexing with node.key()

####Syntax
node.led(low, high)

####Parameters
Low: LED off time, LED keeps on when low=0. Unit: milliseconds, time resolution: 80~100ms<br />
High: LED on time. Unit: milliseconds, time resolution: 80~100ms

####Returns
nil

####Example

```lua
    -- turn led on forever.
    node.led(0);
```

####See also
**-** [node.key](#nodekey)

**-** [Back to Index](#index)

<a id="nodeinput"></a>
## node.input()
####Description
accept a string and put the string into Lua interpretor.<br />
same as pcall(loadstring(str)) but support multi seperated line.

####Syntax
node.input(str)

####Parameters
str: Lua chunk

####Returns
nil

####Example

```lua
    -- never use node.input() in console. no effect.
    sk:on("receive", function(conn, payload) node.input(payload) end)
```

####See also
**-**   []()

**-** [Back to Index](#index)

<a id="nodeoutput"></a>
## node.output()
####Description
direct output from lua interpretor to a call back function.

####Syntax
node.output(function(str), serial_debug)

####Parameters
function(str): a function accept every output as str, and can send the output to a socket.<br />
serial_debug: 1 output also show in serial. 0: no serial output.

####Returns
nil

####Example

```lua
    function tonet(str)
      sk:send(str)
      -- print(str) WRONG!!! never ever print something in this function
      -- because this will cause a recursive function call!!!
    end
    node.ouput(tonet, 1)  -- serial also get the lua output.
```

```lua
    -- a simple telnet server
    s=net.createServer(net.TCP) 
    s:listen(2323,function(c) 
       con_std = c 
       function s_output(str) 
          if(con_std~=nil) 
             then con_std:send(str) 
          end 
       end 
       node.output(s_output, 0)   -- re-direct output to function s_ouput.
       c:on("receive",function(c,l) 
          node.input(l)           -- works like pcall(loadstring(l)) but support multiple separate line
       end) 
       c:on("disconnection",function(c) 
          con_std = nil 
          node.output(nil)        -- un-regist the redirect output function, output goes to serial
       end) 
    end)
```

####See also
**-**   []()

**-** [Back to Index](#index)

<a id="nodereadv33"></a>
## node.readvdd33()
####Description
Reading vdd33 pin voltage

####Syntax
node.readvdd33()

####Parameters
no parameters
####Returns
mV

####Example

```lua
    print(node.readvdd33())
```
output
>3345

```lua
    v = node.readvdd33() / 1000
    print(v)
    v=nil
```
output
>3.315

####See also
**-**   []()

**-** [Back to Index](#index)

<a id="nodecompile"></a>
## node.compile()
####Description
compile lua text file into lua bytecode file, and save it as .lc file.

####Syntax
node.compile("file.lua")

####Parameters
lua text file end with ".lua"
####Returns
nil

####Example

```lua
  file.open("hello.lua","w+")
  file.writeline([[print("hello nodemcu")]])
  file.writeline([[print(node.heap())]])
  file.close()

  node.compile("hello.lua")
  dofile("hello.lua")
  dofile("hello.lc")
```

####See also
**-**   []()

**-** [Back to Index](#index)

<a id="nodesetcpufreq"></a>
## node.setcpufreq()
####Description
Change the working CPU Frequency

####Syntax
node.setcpufreq(speed)

####Parameters
speed: node.CPU80MHZ or node.CPU160MHZ

####Returns
return targe CPU Frequency

####Example

```lua
    node.setcpufreq(node.CPU80MHZ)
```

####See also

**-**   []()

**-** [Back to Index](#index)

<a id="noderestore"></a>
## node.restore()
####Description
Restore all configuration of Wi-Fi system.

####Syntax
node.restore()

####Parameters
none

####Returns
none

####Example

```lua
    node.restore()
```

####See also

**-**   []()

**-** [Back to Index](#index)


#file module

<a id="fileremove"></a>
## file.remove()
####Description
remove file from file system.

####Syntax
file.remove(filename)

####Parameters
filename: file to remove

####Returns
nil

####Example

```lua
    -- remove "foo.lua" from file system.
    file.remove("foo.lua")
```

####See also
**-**   [file.open()](#file_open)<br />
**-**   [file.close()](#file_close)

**-** [Back to Index](#index)

<a id="fileopen"></a>
## file.open()
####Description
open file.

####Syntax
file.open(filename, mode)

####Parameters
filename: file to be opened, directories are not supported<br />
mode:<br />
*    "r": read mode (the default)<br />
*    "w": write mode<br />
*    "a": append mode<br />
*    "r+": update mode, all previous data is preserved<br />
*    "w+": update mode, all previous data is erased<br />
*    "a+": append update mode, previous data is preserved, writing is only allowed at the end of file

####Returns
nil: file not opened, or not exists.
true: file opened ok.

####Example

```lua
    -- open 'init.lua', print the first line.
    file.open("init.lua", "r")
    print(file.readline())
    file.close()
```

####See also
**-**   [file.close()](#file_close)<br />
**-**   [file.readline()](#file_readline)

**-** [Back to Index](#index)

<a id="fileclose"></a>
## file.close()
####Description
close the file.

####Syntax
file.close()

####Parameters
nil

####Returns
nil

####Example

```lua
    -- open 'init.lua', print the first line.
    file.open("init.lua", "r")
    print(file.readline())
    file.close()
```

####See also
**-**   [file.open()](#file_open)<br />
**-**   [file.readline()](#file_readline)

**-** [Back to Index](#index)

<a id="filereadline"></a>
## file.readline()
####Description
read one line of file which is opened before.

####Syntax
file.readline()

####Parameters
nil

####Returns
file content in string, line by line, include EOL('\n')<br />
return nil when EOF.

####Example

```lua
    -- print the first line of 'init.lua'
    file.open("init.lua", "r")
    print(file.readline())
    file.close()
```

####See also
**-**   [file.open()](#file_open)<br />
**-**   [file.close()](#file_close)

**-** [Back to Index](#index)

<a id="filewriteline"></a>
## file.writeline()
####Description
write string to file and add a '\n' at the end.

####Syntax
file.writeline(string)

####Parameters
string: content to be write to file

####Returns
true: write ok.
nil: there is error

####Example

```lua
    -- open 'init.lua' in 'a+' mode
    file.open("init.lua", "a+")
    -- write 'foo bar' to the end of the file
    file.writeline('foo bar')
    file.close()
```

####See also
**-**   [file.open()](#file_open)<br />
**-**   [file.write()](#file_write)

**-** [Back to Index](#index)

<a id="fileread"></a>
## file.read()
####Description
read content of file which is opened before.

####Syntax
file.read()

####Parameters
if nothing passed in, read all byte in file.
if pass a number n, then read n byte from file, or EOF is reached.
if pass a string "q", then read until 'q' or EOF is reached. 

####Returns
file content in string<br />
return nil when EOF.

####Example

```lua
    -- print the first line of 'init.lua'
    file.open("init.lua", "r")
    print(file.read('\r'))
    file.close()

    -- print the first 5 byte of 'init.lua'
    file.open("init.lua", "r")
    print(file.read(5))
    file.close()
```

####See also
**-**   [file.open()](#file_open)<br />
**-**   [file.close()](#file_close)

**-** [Back to Index](#index)

<a id="filewrite"></a>
## file.write()
####Description
write string to file.

####Syntax
file.write(string)

####Parameters
string: content to be write to file.

####Returns
true: write ok.
nil: there is error

####Example

```lua
    -- open 'init.lua' in 'a+' mode
    file.open("init.lua", "a+")
    -- write 'foo bar' to the end of the file
    file.write('foo bar')
    file.close()
```

####See also
**-**   [file.open()](#file_open)<br />
**-**   [file.writeline()](#file_writeline)

**-** [Back to Index](#index)

<a id="fileflush"></a>
## file.flush()
####Description
flush to file.

####Syntax
file.flush()

####Parameters
nil

####Returns
nil

####Example

```lua
    -- open 'init.lua' in 'a+' mode
    file.open("init.lua", "a+")
    -- write 'foo bar' to the end of the file
    file.write('foo bar')
    file.flush()
    file.close()
```

####See also
**-**   [file.open()](#file_open)<br />
**-**   [file.writeline()](#file_writeline)

**-** [Back to Index](#index)

<a id="fileseek"></a>
## file.seek()
####Description
Sets and gets the file position, measured from the beginning of the file, to the position given by offset plus a base specified by the string whence.

####Syntax
file.seek(whence, offset)

####Parameters
whence:<br />
"set": base is position 0 (beginning of the file);<br />
"cur": base is current position;(default value)<br />
"end": base is end of file;<br />
offset: default 0

####Returns
success: returns the final file position<br />
fail: returns nil

####Example

```lua
    -- open 'init.lua' in 'a+' mode
    file.open("init.lua", "a+")
    -- write 'foo bar' to the end of the file
    file.write('foo bar')
    file.flush()
    file.seek("set")
    print(file.readline())
    file.close()
```

####See also
**-**   [file.open()](#file_open)<br />
**-**   [file.writeline()](#file_writeline)

**-** [Back to Index](#index)

<a id="filelist"></a>
## file.list()
####Description
list all files.

####Syntax
file.list()

####Parameters
nil

####Returns
a lua table which contains the {file name: file size} pairs

####Example

```lua
    l = file.list();
    for k,v in pairs(l) do
      print("name:"..k..", size:"..v)
    end
```

####See also
**-**   [file.remove()](#file_remove)

**-** [Back to Index](#index)

<a id="fileformat"></a>
## file.format()
####Description
format file system.

####Syntax
file.format()

####Parameters
nil

####Returns
nil

####Example

```lua
    file.format()
```

####See also
**-**   [file.remove()](#file_remove)

**-** [Back to Index](#index)

<a id="filerename"></a>
## file.rename()
####Description
rename a file. **NOTE:** the current opened file will be closed.

####Syntax
file.rename(oldname, newname)

####Parameters
oldname: old file name, directories are not supported<br />
newname: new file name, directories are not supported<br />

####Returns
false: rename failed.
true: rename ok.

####Example

```lua
    -- rename file 'temp.lua' to 'init.lua'.
    file.rename("temp.lua","init.lua")
```

####See also
**-**   [file.close()](#file_close)<br />

**-** [Back to Index](#index)

<a id="filefsinfo"></a>
## file.fsinfo()
####Description
Get file system info

####Syntax
* `file.fsinfo()`

####Parameters
* `nil`

####Returns
* `remaining` (number)
* `used`      (number)
* `total`     (number)

####Example

```lua
    -- get file system info
    remaining, used, total=file.fsinfo()
    print("\nFile system info:\nTotal : "..total.." Bytes\nUsed : "..used.." Bytes\nRemain: "..remain.." Bytes\n")
```

####See also

**-** [Back to Index](#index)


#wifi module
##CONSTANT
wifi.STATION, wifi.SOFTAP, wifi.STATIONAP

<a id="wifisetmode"></a>
## wifi.setmode()
####Description
setup wifi operation mode.

* wifi.STATION is when the device is connected to another wifi router. This is often done to give the device access to the internet. 
* wifi.SOFTAP is when the device is acting as ONLY an access point. This mode will allow you to see the device in the list of wifi networks. In this mode your computer can connect to the device creating a local area network. Unless you change the value, the ESP8266 device will be given a local IP address of 192.168.4.1 and assign your computer the next available IP, such as: 192.168.4.2.
* wifi.STATIONAP is a combination of wifi.STATION and wifi.SOFTAP. It allows you to create a local wifi connection AND connect to another wifi router.

####Syntax
wifi.setmode(mode)

####Parameters
mode: value should be: 
* wifi.STATION
* wifi.SOFTAP
* wifi.STATIONAP

####Returns
current mode after setup

####Example

```lua
    wifi.setmode(wifi.STATION)
```

####See also
**-**   [wifi.getmode()](#wifi_getmode)


**-** [Back to Index](#index)


## wifi.getmode()
####Description
get wifi operation mode.

####Syntax
wifi.getmode()

####Parameters
nil

####Returns
wifi operation mode

####Example

```lua
    print(wifi.getmode())
```

####See also
**-**   [wifi.setmode()](#wifi_setmode)


**-** [Back to Index](#index)


## wifi.getchannel()
####Description
get current wifi channel.

####Syntax
wifi.getchannel()

####Parameters
nil

####Returns
current wifi channel

####Example

```lua
    print(wifi.getchannel())
```

####See also

**-** [Back to Index](#index)


## wifi.setphymode()
####Description
Setup wifi physical mode.
 
* wifi.PHYMODE_B
    802.11b, More range, Low Transfer rate, More current draw
* wifi.PHYMODE_G
    802.11g, Medium range, Medium transfer rate, Medium current draw
* wifi.PHYMODE_N
    802.11n, Least range, Fast transfer rate, Least current draw (STATION ONLY)
Information from the Espressif datasheet v4.3

|           Parameters                        |Typical Power Usage|
|--------------------------------------------|-------------------|
| Tx 802.11b, CCK 11Mbps, P OUT=+17dBm       |     170 mA        |
|Tx 802.11g, OFDM 54Mbps, P OUT =+15dBm      |     140 mA        |
|Tx 802.11n, MCS7 65Mbps, P OUT =+13dBm      |     120 mA        |
Rx 802.11b, 1024 bytes packet length, -80dBm |      50 mA        |
Rx 802.11g, 1024 bytes packet length, -70dBm |      56 mA        |
Rx 802.11n, 1024 bytes packet length, -65dBm |      56 mA        |

####Syntax
wifi.setphymode(mode)

####Parameters
mode: value should be: 
* wifi.PHYMODE_B
* wifi.PHYMODE_G
* wifi.PHYMODE_N

####Returns
Current physical mode after setup

####Example

```lua
   --STATION 
   wifi.setphymode()
```
####See also
**-**   [wifi.getphymode()](#wifi_getphymode)


**-** [Back to Index](#index)


## wifi.getphymode()
####Description
get wifi physical mode.

####Syntax
wifi.getmode()

####Parameters
nil

####Returns
wifi physical mode
* 1: wifi.PHYMODE_B
* 2: wifi.PHYMODE_G
* 3: wifi.PHYMODE_N

####Example

```lua
    print(wifi.getphymode())
```

####See also
**-**   [wifi.setphymode()](#wifisetphymode)


**-** [Back to Index](#index)


## wifi.startsmart()
####Description
starts to auto configuration, if success set up ssid and pwd automatically.<br />
in new method, must using under wifi.STATION mode.

####Syntax
[old] wifi.startsmart(channel, function succeed_callback())<br />
[new] wifi.startsmart(type, function succeed_callback(ssid, password))

####Parameters

[old]<br />
channel: 1~13, startup channel for searching, if nil, default to 6.  20 seconds for each channel.<br />
succeed_callback: callback function called after configuration, which is called when got password and connected to AP.<br />
[new]<br />
type: 0~1. 0 means use ESP_TOUCH, 1 means use AIR_KISS. The APP (Android and iOS) can download with full source code from https://github.com/espressifapp. Note: dev096 branch only suppurt ESP Touch V021, please check out old version. <br />
succeed_callback: with 2 arguments, ssid and password, called after configuration.

####Returns
nil

####Example

```lua
    -- old
    wifi.startsmart(6, function() end)
    -- new
    wifi.setmode(wifi.STATION)
    wifi.startsmart(0, 
        function(ssid, password) 
            print(string.format("Success. SSID:%s ; PASSWORD:%s", ssid, password))
        end
    )
```

####See also
**-**   [wifi.stopsmart()](#wifi_stopsmart)


**-** [Back to Index](#index)


## wifi.stopsmart()
####Description
stop the configuring process.

####Syntax
wifi.stopsmart()

####Parameters
nil

####Returns
nil

####Example

```lua
    wifi.stopsmart()
```

####See also
**-**   [wifi.startsmart()](#wifi_startsmart)

**-** [Back to Index](#index)


## wifi.sleeptype()
####Description
config the sleep type for wifi modem.

####Syntax
type_actual = wifi.sleeptype(type_need)

####Parameters
type_need:<br />
wifi.NONE_SLEEP, wifi.LIGHT_SLEEP, wifi.MODEM_SLEEP

####Returns
type_actual:<br />
wifi.NONE_SLEEP, wifi.LIGHT_SLEEP, wifi.MODEM_SLEEP

####Example

```lua
    realtype = wifi.sleeptype(wifi.MODEM_SLEEP)
```

####See also
**-**   [node.dsleep()](#node_dsleep)

**-** [Back to Index](#index)


## wifi.sta.getconfig()
####Description
Get wifi station configuration.<br />
Note: If bssid_set is equal to 0 then bssid is irrelevant 

####Syntax
ssid, password, bssid_set, bssid=wifi.sta.getconfig()

####Parameters
nil

####Returns
ssid, password, bssid_set, bssid

####Example

```lua
   --Get current Station configuration
   ssid, password, bssid_set, bssid=wifi.sta.getconfig()
   print("\nCurrent Station configuration:\nSSID : "..ssid
   .."\nPassword  : "..password
   .."\nBSSID_set  : "..bssid_set
   .."\nBSSID: "..bssid.."\n")
   ssid, password, bssid_set, bssid=nil, nil, nil, nil
```

####See also
**-**   [wifi.sta.connect()](#wifi_sta_connect)<br />
**-**   [wifi.sta.disconnect()](#wifi_sta_disconnect)


**-** [Back to Index](#index)


## wifi.sta.config()
####Description
Set wifi station configuration

####Syntax
wifi.sta.config(ssid, password)<br />
wifi.sta.config(ssid, password, auto)<br />
wifi.sta.config(ssid, password, bssid)<br />
wifi.sta.config(ssid, password, auto, bssid)<br />

####Parameters

- ssid: string which is less than 32 bytes.<br />
- password: string which is less than 64 bytes.<br />
- auto: value of 0 or 1 (Default is 1)<br />
  - 0: Disable auto connect and remain disconnected from Access Point <br />
  - 1: Enable auto connect and connect to Access Point.<br />
- bssid: String that contains the MAC address of the Access Point, (optional).<br />
  - You can set bssid if you have multiple Access Points with the same ssid.<br />
  - Note: if you set bssid for a specific SSID and would like to configure station to connect to the same ssid only without the bssid requirement, you MUST first configure to station to a different ssid first, then connect to the desired ssid<br />
  - The following formats are valid:
    - "DE-C1-A5-51-F1-ED"
    - "AC-1D-1C-B1-0B-22"
    - "DE AD BE EF 7A C0"

####Returns
nil

####Example

```lua
   --Connect to Access Point automatically when in range
   wifi.sta.config("myssid", "password")
      
   --Connect to Access Point, User decides when to connect/disconnect to/from AP
   wifi.sta.config("myssid", "mypassword", 0)
   wifi.sta.connect()
   --do some wifi stuff
   wifi.sta.disconnect()
   
   --Connect to specific Access Point automatically when in range
   wifi.sta.config("myssid", "mypassword", "12:34:56:78:90:12")

   --Connect to specific Access Point, User decides when to connect/disconnect to/from AP
   wifi.sta.config("myssid", "mypassword", 0, "12:34:56:78:90:12")
   wifi.sta.connect()
   --do some wifi stuff
   wifi.sta.disconnect()
```

####See also
**-**   [wifi.sta.connect()](#wifi_sta_connect)<br />
**-**   [wifi.sta.disconnect()](#wifi_sta_disconnect)


**-** [Back to Index](#index)


## wifi.sta.connect()
####Description
connect to AP in station mode.

####Syntax
wifi.sta.connect()

####Parameters
nil


####Returns
nil

####Example

```lua
    wifi.sta.connect()
```

####See also
**-**   [wifi.sta.disconnect()](#wifi_sta_disconnect)<br />
**-**   [wifi.sta.config()](#wifi_sta_config)


**-** [Back to Index](#index)


## wifi.sta.disconnect()
####Description
disconnect from AP in station mode.

####Syntax
wifi.sta.disconnect()

####Parameters
nil


####Returns
nil

####Example

```lua
    wifi.sta.disconnect()
```

####See also
**-**   [wifi.sta.config()](#wifi_sta_config)<br />
**-**   [wifi.sta.connect()](#wifi_sta_connect)


**-** [Back to Index](#index)


## wifi.sta.autoconnect()
####Description
auto connect to AP in station mode.

####Syntax
wifi.sta.autoconnect(auto)

####Parameters
auto: 0 to disable auto connecting. 1 to enable auto connecting


####Returns
nil

####Example

```lua
    wifi.sta.autoconnect()
```

####See also
**-**   [wifi.sta.config()](#wifi_sta_config)<br />
**-**   [wifi.sta.connect()](#wifi_sta_connect)<br />
**-**   [wifi.sta.disconnect()](#wifi_sta_disconnect)


**-** [Back to Index](#index)


## wifi.sta.getip()
####Description
get ip, netmask, gateway address in station mode.

####Syntax
wifi.sta.getip()

####Parameters
nil


####Returns
ip, netmask, gateway address in string, for example:"192.168.0.111"<br />
return nil if ip = "0.0.0.0".

####Example

```lua
    -- print current ip, netmask, gateway
    print(wifi.sta.getip())
    -- 192.168.0.111  255.255.255.0  192.168.0.1
    ip = wifi.sta.getip()
    print(ip)
    -- 192.168.0.111
    ip, nm = wifi.sta.getip()
    print(nm)
    -- 255.255.255.0

```

####See also
**-**   [wifi.sta.getmac()](#wifi_sta_getmac)


**-** [Back to Index](#index)


## wifi.sta.setip()
####Description
set ip, netmask, gateway address in station mode.

####Syntax
wifi.sta.setip(cfg)

####Parameters
cfg: table contain ip, netmask, and gateway<br />
```lua
{
  ip="192.168.0.111",
  netmask="255.255.255.0",
  gateway="192.168.0.1"
}
```

####Returns
true if success, false if fail.

####Example

```lua
  cfg =
  {
    ip="192.168.0.111",
    netmask="255.255.255.0",
    gateway="192.168.0.1"
  }
  wifi.sta.setip(cfg)

```

####See also
**-**   [wifi.sta.setmac()](#wifi_sta_setmac)

**-** [Back to Index](#index)


## wifi.sta.getmac()
####Description
get mac address in station mode.

####Syntax
wifi.sta.getmac()

####Parameters
nil


####Returns
mac address in string, for example:"18-33-44-FE-55-BB"

####Example

```lua
    -- print current mac address
    print(wifi.sta.getmac())
```

####See also
**-**   [wifi.sta.getip()](#wifi_sta_getip)

**-** [Back to Index](#index)


## wifi.sta.setmac()
####Description
set mac address in station mode.

####Syntax
wifi.sta.setmac(mac)

####Parameters
mac address in string, for example:"DE:AD:BE:EF:7A:C0"

####Returns
true if success, false if fail.

####Example
```lua
    print(wifi.sta.setmac("DE:AD:BE:EF:7A:C0"))
```

####See also
**-**   [wifi.sta.setip()](#wifi_sta_setip)

**-** [Back to Index](#index)


## wifi.sta.getap()
####Description
scan and get ap list as a lua table into callback function.

####Syntax
wifi.sta.getap(function(table))
wifi.sta.getap(cfg, function(table))
wifi.sta.getap(format, function(table))
wifi.sta.getap(cfg, format, function(table))

####Parameters
- cfg: table that contains scan configuration
  - ssid: ssid == nil, don't filter ssid. 
  - bssid: bssid == nil, don't filter bssid.
  - channel: channel == 0, scan all channels, otherwise scan set channel.(Default is 0)
  - show_hidden: show_hidden == 1, get info for router with hidden ssid.(Default is 0)
- format: Select output table format, 0 or 1 is valid.(0 is Default)
  - 0: Old format (SSID : Authmode, RSSI, BSSID, Channel) 
    - NOTE: When using old format for table output, any duplicate SSIDs will be discarded.
  - 1: New format (BSSID : SSID, RSSI, Authmode, Channel)
- function(table): a callback function to receive ap table when scan is done<br />
  - This function receives a table, the key is the ssid, value is other info in format: authmode,rssi,bssid,channel
  - If you are using the new output format, the key is the bssid, value is other info in format: ssid,rssi,authmode,channel

####Returns
nil

####Example

```lua
  -- print ap list
    function listap(t)
      for k,v in pairs(t) do
        print(k.." : "..v)
      end
    end
    wifi.sta.getap(listap)

  -- Print AP list that is easier to read
	function listap(t) -- (SSID : Authmode, RSSI, BSSID, Channel)
	 print("\n"..string.format("%32s","SSID").."\tBSSID\t\t\t\t  RSSI\t\tAUTHMODE\tCHANNEL")
	 for ssid,v in pairs(t) do
	  local authmode, rssi, bssid, channel = string.match(v, "([^,]+),([^,]+),([^,]+),([^,]+)")
	  print(string.format("%32s",ssid).."\t"..bssid.."\t  "..rssi.."\t\t"..authmode.."\t\t\t"..channel)
	 end
	end
	wifi.sta.getap(listap)

--NOTE: The rest of the examples use the new style output format

  -- print ap list
    function listap(t)
      for k,v in pairs(t) do
        print(k.." : "..v)
      end
    end
    wifi.sta.getap(1, listap)

  -- Print AP list that is easier to read
    function listap(t) -- (SSID : Authmode, RSSI, BSSID, Channel)
     print("\n\t\t\tSSID\t\t\t\t\tBSSID\t\t\t  RSSI\t\tAUTHMODE\t\tCHANNEL")
      for bssid,v in pairs(t) do
       local ssid, rssi, authmode, channel = string.match(v, "([^,]+),([^,]+),([^,]+),([^,]+)")
        print(string.format("%32.s",ssid).."\t"..bssid.."\t  "..rssi.."\t\t"..authmode.."\t\t\t"..channel)
      end
    end
    wifi.sta.getap(1, listap)

  --check for specific AP
    function listap(t)
     print("\n\t\t\tSSID\t\t\t\t\tBSSID\t\t\t  RSSI\t\tAUTHMODE\t\tCHANNEL")
      for bssid,v in pairs(t) do
       local ssid, rssi, authmode, channel = string.match(v, "([^,]+),([^,]+),([^,]+),([^,]+)")
        print(string.format("%32.s",ssid).."\t"..bssid.."\t  "..rssi.."\t\t"..authmode.."\t\t\t"..channel)
      end
    end
   scan_cfg={}
   scan_cfg.ssid="myssid" 
   scan_cfg.bssid="AA:AA:AA:AA:AA:AA" 
   scan_cfg.channel=0
   scan_cfg.show_hidden=1
   wifi.sta.getap(scan_cfg, 1, listap)

   --get RSSI for currently configured AP
   function listap(t)
     for bssid,v in pairs(t) do
      local ssid, rssi, authmode, channel = string.match(v, "([^,]+),([^,]+),([^,]+),([^,]+)")
       print("CURRENT RSSI IS: "..rssi)
     end
   end
  ssid, tmp, bssid_set, bssid=wifi.sta.getconfig() 
  scan_cfg={}
  scan_cfg.ssid=ssid 
  if bssid_set==1 then scan_cfg.bssid=bssid else scan_cfg.bssid=nil end
  scan_cfg.channel=wifi.getchannel()
  scan_cfg.show_hidden=0
  ssid, tmp, bssid_set, bssid=nil, nil, nil, nil
  wifi.sta.getap(scan_cfg, 1, listap)

```

####See also
**-**   [wifi.sta.getip()](#wifi_sta_getip)

**-** [Back to Index](#index)


## wifi.sta.status()
####Description
get current status in station mode.

####Syntax
wifi.sta.status()

####Parameters
nil

####Returns
number： 0~5
* 0: STATION_IDLE,
* 1: STATION_CONNECTING,
* 2: STATION_WRONG_PASSWORD,
* 3: STATION_NO_AP_FOUND,
* 4: STATION_CONNECT_FAIL,
* 5: STATION_GOT_IP.

####See also
**-**   []()

**-** [Back to Index](#index)


## wifi.sta.getbroadcast()
####Description
get getbroadcast address in station mode.

####Syntax
wifi.sta.getbroadcast()

####Parameters
nil


####Returns
getbroadcast address in string, for example:"192.168.0.255"<br />
return nil if ip = "0.0.0.0".

####Example

```lua
    bc = wifi.sta.getbroadcast()
    print(bc)
    -- 192.168.0.255

```

####See also
**-**   [wifi.sta.getip()](#wifi_sta_getip)


**-** [Back to Index](#index)


#wifi.ap module


## wifi.ap.config()
####Description
set ssid and pwd in ap mode. Be sure to make the pwd value at least 8 characters! If you don't make the pwd value 8 characters, it will default to no password and not set the value for ssid. It will still work as an access point, but you will see a name in your wifi list like: ESP_9997C3

####Syntax
wifi.ap.config(cfg)

####Parameters
cfg: lua table to setup ap.

####Example:

```lua
     cfg={}
     cfg.ssid="myssid"
     cfg.pwd="mypassword"
     wifi.ap.config(cfg)
```

####Returns
nil

####See also
**-**    []()

**-** [Back to Index](#index)


## wifi.ap.getip()
####Description
get ip, netmask, gateway in ap mode.

####Syntax
wifi.ap.getip()

####Parameters
nil

####Returns
ip, netmask, gateway address in string, for example:"192.168.0.111"<br />
return nil if ip = "0.0.0.0".

####Example

```lua
    -- print current ip, netmask, gateway
    print(wifi.ap.getip())
    -- 192.168.4.1  255.255.255.0  192.168.4.1
    ip = wifi.ap.getip()
    print(ip)
    -- 192.168.4.1
    ip, nm = wifi.ap.getip()
    print(nm)
    -- 255.255.255.0
    ip, nm, gw = wifi.ap.getip()
    print(gw)
    -- 192.168.4.1
```

####See also
**-**   [wifi.ap.getmac()](#wifi_ap_getmac)


**-** [Back to Index](#index)


## wifi.ap.setip()
####Description
set ip, netmask, gateway address in ap mode.

####Syntax
wifi.ap.setip(cfg)

####Parameters
cfg: table contain ip, netmask, and gateway<br />
```lua
{
  ip="192.168.1.1",
  netmask="255.255.255.0",
  gateway="192.168.1.1"
}
```

####Returns
true if success, false if fail.

####Example

```lua
  cfg =
  {
    ip="192.168.1.1",
    netmask="255.255.255.0",
    gateway="192.168.1.1"
  }
  wifi.ap.setip(cfg)

```

####See also
**-**   [wifi.ap.setmac()](#wifi_ap_setmac)

**-** [Back to Index](#index)


## wifi.ap.getmac()
####Description
get mac address in ap mode.

####Syntax
wifi.ap.getmac()

####Parameters
nil

####Returns
mac address in string, for example:"1A-33-44-FE-55-BB"

####Example

```lua
    wifi.ap.getmac()
```

####See also
**-**   [wifi.ap.getip()](#wifi_ap_getip)

**-** [Back to Index](#index)


## wifi.ap.setmac()
####Description
set mac address in ap mode.

####Syntax
wifi.ap.setmac(mac)

####Parameters
mac address in byte string, for example:"AC-1D-1C-B1-0B-22"

####Returns
true if success, false if fail.

####Example
```lua
    print(wifi.ap.setmac("AC-1D-1C-B1-0B-22"))
```

####See also
**-**   [wifi.ap.setip()](#wifi_ap_setip)

**-** [Back to Index](#index)


## wifi.ap.getbroadcast()
####Description
get getbroadcast address in ap mode.

####Syntax
wifi.ap.getbroadcast()

####Parameters
nil


####Returns
getbroadcast address in string, for example:"192.168.0.255"<br />
return nil if ip = "0.0.0.0".

####Example

```lua
    bc = wifi.ap.getbroadcast()
    print(bc)
    -- 192.168.0.255

```

####See also
**-**   [wifi.ap.getip()](#wifi_ap_getip)


**-** [Back to Index](#index)

#timer module


## tmr.delay()
####Description
delay us micro seconds.

####Syntax
tmr.delay(us)

####Parameters
us: delay time in micro second

####Returns
nil

####Example

```lua
    -- delay 100us
    tmr.delay(100)
```

####See also
**-**   [tmr.now()](#tmrnow)


**-** [Back to Index](#index)


## tmr.now()
####Description
return the current value of system counter: uint31, us.

####Syntax
tmr.now()

####Parameters
nil

####Returns
uint31: value of counter

####Example

```lua
    -- print current value of counter
    print(tmr.now())
```

####See also
**-**   [tmr.delay()](#tmrdelay)


**-** [Back to Index](#index)


## tmr.alarm()
####Description
alarm time.

####Syntax
tmr.alarm(id, interval, repeat, function do())

####Parameters
id: 0~6, alarmer id.
Interval: alarm time, unit: millisecond<br />
repeat: 0 - one time alarm, 1 - repeat<br />
function do(): callback function for alarm timed out

####Returns
nil

####Example

```lua
    -- print "hello world" every 1000ms
    tmr.alarm(0, 1000, 1, function() print("hello world") end )
```

####See also
**-**   [tmr.now()](#tmrnow)


**-** [Back to Index](#index)


## tmr.stop()
####Description

stop alarm.<br />

####Syntax
tmr.stop(id)

####Parameters
id: 0~6, alarmer id.

####Returns
nil

####Example

```lua
    -- print "hello world" every 1000ms
    tmr.alarm(1, 1000, 1, function() print("hello world") end )

    -- something else

    -- stop alarm
    tmr.stop(1)
```

####See also
**-**   [tmr.now()](#tmrnow)


**-** [Back to Index](#index)


## tmr.wdclr()
####Description
clear system watchdog counter.<br />

####Syntax
tmr.wdclr()

####Parameters
nil.

####Returns
nil

####Example

```lua
    for i=1,10000 do 
      print(i)
      tmr.wdclr()   -- should call tmr.wdclr() in a long loop to avoid hardware reset caused by watchdog.
    end 
```

####See also
**-**   [tmr.delay()](#tmrdelay)

**-** [Back to Index](#index)


## tmr.time()
####Description
return rtc time since start up in second, uint31 form.<br />

####Syntax
tmr.time()

####Parameters
nil.

####Returns
number

####Example

####See also
**-**   [tmr.now()](#tmrnow)

**-** [Back to Index](#index)


#GPIO module
##CONSTANT
gpio.OUTPUT, gpio.INPUT, gpio.INT, gpio.HIGH, gpio.LOW


## gpio.mode()
####Description
initialize pin to GPIO mode, set the pin in/out mode, internal pullup.

####Syntax
gpio.mode(pin, mode, pullup)

####Parameters
pin: 0~12, IO index<br />
mode: gpio.OUTPUT or gpio.INPUT, or gpio.INT(interrupt mode)
pullup: gpio.PULLUP or gpio.FLOAT, default: gpio.FLOAT.

####Returns
nil

####Example

```lua
    -- set gpio 0 as output.
    gpio.mode(0, gpio.OUTPUT)

```

####See also
**-**   [gpio.read()](#gpioread)


**-** [Back to Index](#index)


## gpio.read()
####Description
read pin value.

####Syntax
gpio.read(pin)

####Parameters
pin: 0~12, IO index

####Returns
number:0 - low, 1 - high

####Example

```lua
    -- read value of gpio 0.
    gpio.read(0)
```

####See also
**-**   [gpio.mode()](#gpiomode)


**-** [Back to Index](#index)


## gpio.write()
####Description
set pin value.

####Syntax
gpio.write(pin)

####Parameters
pin: 0~12, IO index<br />
level: gpio.HIGH or gpio.LOW

####Returns
nil

####Example

```lua
    -- set pin index 1 to GPIO mode, and set the pin to high.
    pin=1
    gpio.mode(pin, gpio.OUTPUT)
    gpio.write(pin, gpio.HIGH)
```

####See also
**-**   [gpio.mode()](#gpiomode)<br />
**-**   [gpio.read()](#gpioread)


**-** [Back to Index](#index)


## gpio.trig()
####Description
set the interrupt callback function for pin.

####Syntax
gpio.trig(pin, type, function(level))

####Parameters
pin: **1~12**, IO index, pin D0 does not support Interrupt.<br />
type: "up", "down", "both", "low", "high", which represent rising edge, falling edge, both edge, low level, high level trig mode separately.<br />
function(level): callback function when triggered. The gpio level is the param. Use previous callback function if undefined here.

####Returns
nil

####Example

```lua
    -- use pin 0 as the input pulse width counter
    pulse1 = 0
    du = 0
    gpio.mode(1,gpio.INT)
    function pin1cb(level)
     du = tmr.now() – pulse1
     print(du)
     pulse1 = tmr.now()
     if level == 1 then gpio.trig(1, "down") else gpio.trig(1, "up") end
    end
    gpio.trig(1, "down",pin1cb)

```

####See also
**-**   [gpio.mode()](#gpiomode)<br />
**-**   [gpio.write()](#gpiowrite)

**-** [Back to Index](#index)


#PWM module


## pwm.setup()
####Description
set pin to PWM mode. Only 3 pins can be set to PWM mode at the most.

####Syntax
pwm.setup(pin, clock, duty)

####Parameters
pin: 1~12, IO index<br />
clock: 1~1000, pwm frequency<br />
duty: 0~1023, pwm duty cycle, max 1023(10bit)

####Returns
nil

####Example

```lua
    -- set pin index 1 as pwm output, frequency is 100Hz, duty cycle is half.
    pwm.setup(1, 100, 512)
```

####See also
**-**   [pwm.start()](#pwmstart)


**-** [Back to Index](#index)


## pwm.close()
####Description
quit PWM mode for specified pin.

####Syntax
pwm.close(pin)

####Parameters
pin: 1~12, IO index

####Returns
nil

####Example

```lua
    pwm.close(1)
```

####See also
**-**   [pwm.start()](#pwmstart)


**-** [Back to Index](#index)


## pwm.start()
####Description
pwm starts, you can detect the waveform on the gpio.

####Syntax
pwm.start(pin)

####Parameters
pin: 1~12, IO index

####Returns
nil

####Example

```lua
    pwm.start(1)
```

####See also
**-**   [pwm.stop()](#pwmstop)


**-** [Back to Index](#index)


## pwm.stop()
####Description
pause the output of PWM waveform.

####Syntax
pwm.stop(pin)

####Parameters
pin: 1~12, IO index

####Returns
nil

####Example

```lua
    pwm.stop(1)
```

####See also
**-**   [pwm.start()](#pwmstart)


**-** [Back to Index](#index)


## pwm.setclock()
####Description

set pwm frequency for pin.<br />
**-Note:** setup pwm frequency will synchronously change others if there are any. Only one PWM frequency can be allowed for the system.

####Syntax
pwm.setclock(pin, clock)

####Parameters
pin: 1~12, IO index.<br />
clock: 1~1000, pwm frequency.

####Returns
nil

####Example

```lua
    pwm.setclock(1, 100)
```

####See also
**-**   [pwm.getclock()](#pwmgetclock)


**-** [Back to Index](#index)


## pwm.getclock()
####Description
get pwm frequency of pin.

####Syntax
pwm.getclock(pin)

####Parameters
pin: 1~12, IO index.

####Returns
number:pwm frequency of pin

####Example

```lua
    print(pwm.getclock(1))
```

####See also
**-**   [pwm.setclock()](#pwmsetclock)


**-** [Back to Index](#index)


## pwm.setduty()
####Description
set duty clycle for pin.

####Syntax
pwm.setduty(pin, duty)

####Parameters
pin: 1~12, IO index<br />
duty: 0~1023, pwm duty cycle, max 1023(10bit).

####Returns
nil

####Example

```lua
    pwm.setduty(1, 512)
```

####See also
**-**   [pwm.getduty()](#pwmgetduty)


**-** [Back to Index](#index)


## pwm.getduty()
####Description
get duty clycle for pin.

####Syntax
pwm.getduty(pin)

####Parameters
pin: 1~12, IO index

####Returns
number: duty cycle, max 1023.

####Example

```lua
    -- D1 is connected to green led
    -- D2 is connected to blue led
    -- D3 is connected to red led
    pwm.setup(1,500,512)
    pwm.setup(2,500,512)
    pwm.setup(3,500,512)
    pwm.start(1)
    pwm.start(2)
    pwm.start(3)
    function led(r,g,b)
      pwm.setduty(1,g)
      pwm.setduty(2,b)
      pwm.setduty(3,r)
    end
    led(512,0,0) --  set led to red
    led(0,0,512) -- set led to blue.

```

####See also
**-**   [pwm.setduty()](#pwmsetduty)

**-** [Back to Index](#index)


#net module
##CONSTANT
net.TCP, net.UDP


## net.createServer()
####Description
create a server.

####Syntax
net.createServer(type, timeout)

####Parameters
type: net.TCP or net.UDP<br />
timeout: for a TCP server, timeout is 1~28800 seconds, for a inactive client to disconnected.

####Returns
net.server sub module

####Example

```lua
    net.createServer(net.TCP, 30) -- 30s timeout
```

####See also
**-** [net.createConnection()](#netcreateconnection)

**-** [Back to Index](#index)


## net.createConnection()
####Description
Create a client.

####Syntax
net.createConnection(type, secure)

####Parameters
type: net.TCP or net.UDP<br />
secure: 1 or 0, 1 for ssl link, 0 for normal link

####Returns
net.socket sub module

####Example

```lua
    net.createConnection(net.UDP, 0)
```

####See also
**-** [net.createServer()](#netcreateserver)

**-** [Back to Index](#index)


#net.server module


## net.server:listen()
####Description
listen on port from [ip] address.

####Syntax
net.server.listen(port,[ip],function(net.socket))

####Parameters
port: port number<br />
ip:ip address string, can be omitted<br />
function(net.socket): callback function, pass to Caller function as param if a connection is created successfully

####Returns
nil

####Example

```lua
    -- create a server
    sv=net.createServer(net.TCP, 30)    -- 30s time out for a inactive client
    -- server listen on 80, if data received, print data to console, and send "hello world" to remote.
    sv:listen(80,function(c)
      c:on("receive", function(c, pl) print(pl) end)
      c:send("hello world")
      end)
```

####See also
**-**   [net.createServer()](#netcreateserver)


**-** [Back to Index](#index)


## net.server:close()
####Description
close server.

####Syntax
net.server.close()

####Parameters
nil

####Returns
nil

####Example

```lua
    -- create a server
    sv=net.createServer(net.TCP, 30)
    -- close server
    sv:close()
```

####See also
**-**   [net.createServer()](#netcreateserver)

**-** [Back to Index](#index)


#net.socket module
## net.socket:connect()
####Description
connect to remote.

####Syntax
connect(port, ip/domain)

####Parameters
port: port number<br />
ip: ip address or domain name in string

####Returns
nil

####See also
**-** [net.socket:on()](#netsocketon)
**-** [Back to Index](#index)

## net.socket:send()
####Description
send data to remote via connection.

####Syntax
send(string, function(sent))

####Parameters
string: data in string which will be sent to remote<br />
function(sent): callback function for sending string

####Returns
`nil`

####See also
**-**   [net.socket:on()](#netsocketon)


**-** [Back to Index](#index)


<a id="nk_on"></a>


## net.socket:on()
####Description
register callback function for event.

####Syntax
on(event, function cb())

####Parameters
`event`: string, which can be: "connection", "reconnection", "disconnection", "receive", "sent"<br />
`function cb(net.socket, [string])`: callback function. The first param is the socket.<br />
If event is "receive",  the second param is received data in string.

####Returns
`nil`

####Example

```lua
    sk=net.createConnection(net.TCP, 0)
    sk:on("receive", function(sck, c) print(c) end )
    sk:connect(80,"192.168.0.66")
    sk:send("GET / HTTP/1.1\r\nHost: 192.168.0.66\r\nConnection: keep-alive\r\nAccept: */*\r\n\r\n")
```

####See also
**-**   [net.createServer()](#netcreateserver)


**-** [Back to Index](#index)


<a id="nk_close"></a>


## net.socket:close()
####Description
close socket.

####Syntax
close()

####Parameters
nil

####Returns
nil

####See also
**-**   [net.createServer()](#netcreateserver)


**-** [Back to Index](#index)


## net.socket:dns()
####Description
get domain ip

####Syntax
dns(domain, function(net.socket, ip))

####Parameters
domain: domain name.<br />
function (net.socket, ip): callback function. The first param is the socket, the second param is the ip address in string.

####Returns
nil

####Example

```lua
    sk=net.createConnection(net.TCP, 0)
    sk:dns("www.nodemcu.com",function(conn,ip) print(ip) end)
    sk = nil
```

####See also
**-**   [net.createServer()](#netcreateserver)

**-** [Back to Index](#index)


#i2c module
##CONSTANT
i2c.SLOW,  i2c.TRANSMITTER, i2c. RECEIVER.  FAST（400k）is not supported for now.


## i2c.setup()
####Description
initialize i2c.

####Syntax
i2c.setup(id, pinSDA, pinSCL, speed)

####Parameters
id = 0<br />
pinSDA: 1~12, IO index<br />
pinSCL: 1~12, IO index<br />
speed:  i2c.SLOW

####Returns
speed: the seted speed.

####See also
**-**   [i2c.read()](#i2cread)


**-** [Back to Index](#index)


## i2c.start()
####Description
start i2c transporting.

####Syntax
i2c.start(id)

####Parameters
id = 0

####Returns
nil

####See also
**-**   [i2c.read()](#i2cread)


**-** [Back to Index](#index)


## i2c.stop()
####Description
stop i2c transporting.

####Syntax
i2c.stop(id)

####Parameters
id = 0

####Returns
nil

####See also
**-**   [i2c.read()](#i2cread)


**-** [Back to Index](#index)


## i2c.address()
####Description
setup i2c address and read/write mode.

####Syntax
i2c.address(id, device_addr, direction)

####Parameters
id=0<br />
device_addr: device address.<br />
direction: i2c.TRANSMITTER for writing mode , i2c. RECEIVER for reading mode

####Returns
true: get ack
false: no ack get

####See also
**-**   [i2c.read()](#i2cread)

**-** [Back to Index](#index)


## i2c.write()
####Description
write data to i2c, data can be multi numbers, string or lua table.

####Syntax
i2c.write(id, data1, data2,...)

####Parameters
id=0<br />
data: data can be numbers, string or lua table.

####Returns
number: number of bytes wrote.

####Example

```lua
    i2c.write(0, "hello", "world")
```

####See also
**-**   [i2c.read()](#i2cread)


**-** [Back to Index](#index)


## i2c.read()
####Description
read data for len bytes.

####Syntax
i2c.read(id, len)

####Parameters
id=0<br />
len: data length

####Returns
string:data received.

####Example

```lua
    id=0
    sda=1
    scl=2

    -- initialize i2c, set pin1 as sda, set pin2 as scl
    i2c.setup(id,sda,scl,i2c.SLOW)

    -- user defined function: read from reg_addr content of dev_addr
    function read_reg(dev_addr, reg_addr)
      i2c.start(id)
      i2c.address(id, dev_addr ,i2c.TRANSMITTER)
      i2c.write(id,reg_addr)
      i2c.stop(id)
      i2c.start(id)
      i2c.address(id, dev_addr,i2c.RECEIVER)
      c=i2c.read(id,1)
      i2c.stop(id)
      return c
    end

    -- get content of register 0xAA of device 0x77
    reg = read_reg(0x77, 0xAA)
    print(string.byte(reg))

```

####See also
**-**   [i2c.write()](#i2cwrite)

**-** [Back to Index](#index)


#adc module
##CONSTANT
none


## adc.read()
####Description
read adc value of id, esp8266 has only one 10bit adc, id=0, pin TOUT

####Syntax
adc.read(id)

####Parameters
id = 0

####Returns
adc value

####See also
**-**   []()

**-** [Back to Index](#index)


## adc.readvdd33()
####Description
Reading vdd33 pin voltage

####Syntax
adc.readvdd33()

####Parameters
no parameters
####Returns
mV

####Example

```lua
    print(adc.readvdd33())
```
output
>3345

```lua
    v = adc.readvdd33() / 1000
    print(v)
    v=nil
```
output
>3.315

####See also
**-**   []()

**-** [Back to Index](#index)


#uart module


##CONSTANT
none


## uart.setup()
####Description
setup uart's baud, databits, parity, stopbits, echo.

####Syntax
uart.setup( id, baud, databits, parity, stopbits, echo )

####Parameters
id = 0, only 1 uart supported.<br />
baud = 300, 600, 1200, 2400, 4800, 9600, 19200, 38400, 57600, 74880, 115200, 230400, 460800, 921600, 1843200, 2686400. <br />
databits = 5, 6, 7, 8. <br />
parity = 0(none).<br />
stopbits = 1(1 stopbit), 2(2 stopbit).<br />
echo = 0(close echo back).

####Returns
baud.

####See also
**-**   []()

**-** [Back to Index](#index)


## uart.on()
####Description
set the callback function to the uart event,<br />
"data" event supported, means there is data input from uart.

####Syntax
uart.on(method, [number/end_char], [function], [run_input])

####Parameters
method = "data", there is data input from uart.<br />
number/end_char: if pass in a number n<255, the callback will called when n chars are received. <br />
if n=0, will receive every char in buffer.<br />
if pass in a one char string "c", the callback will called when "c" is encounterd, or max n=255 received.<br />
function: callback function, event "data" has a callback like this: function(data) end<br />
run_input: 0 or 1, 0: input from uart will not go into lua interpreter, can accept binary data.<br />
1: input from uart will go into lua interpreter, and run.

####Returns
nil

####Example

```lua
    -- when 4 chars is received.
    uart.on("data", 4, 
      function(data)
        print("receive from uart:", data)
        if data=="quit" then 
          uart.on("data") 
        end        
    end, 0)
    -- when '\r' is received.
    uart.on("data", "\r", 
      function(data)
        print("receive from uart:", data)
        if data=="quit\r" then 
          uart.on("data") 
        end        
    end, 0)
```

####See also
**-**   []()

**-** [Back to Index](#index)


## uart.write()
####Description
write string to uart.

####Syntax
uart.write( id, string1, string2... )

####Parameters
id = 0, only 1 uart supported.<br />
string1..n: string write to uart.

####Returns
nil

####See also
**-**   []()

**-** [Back to Index](#index)


#onewire module


##CONSTANT
none


## ow.setup()
####Description
set a pin in onewire mode.<br />

####Syntax
ow.setup(pin)

####Parameters
pin: 1~12, IO index<br />

####Returns
nil

####See also
**-**   []()


**-** [Back to Index](#index)


## ow.reset()
####Description
Perform a 1-Wire reset cycle. <br />

####Syntax
ow.reset(pin)

####Parameters
pin: 1~12, IO index<br />

####Returns
number: Returns 1 if a device responds with a presence pulse.  Returns 0 if there is no device or the bus is shorted or otherwise held low for more than 250uS

####See also
**-**   []()


**-** [Back to Index](#index)


## ow.skip()
####Description
Issue a 1-Wire rom skip command, to address all on bus. <br />

####Syntax
ow.skip(pin)

####Parameters
pin: 1~12, IO index<br />

####Returns
nil

####See also
**-**   []()


**-** [Back to Index](#index)


## ow.select()
####Description
Issue a 1-Wire rom select command, make sure you do the ow.reset(pin) first. <br />

####Syntax
ow.select(pin, rom)

####Parameters
pin: 1~12, IO index<br />
rom: string value, len 8, rom code of the salve device

####Returns
nil

####Example
```lua
-- 18b20 Example
pin = 9
ow.setup(pin)
count = 0
repeat
  count = count + 1
  addr = ow.reset_search(pin)
  addr = ow.search(pin)
  tmr.wdclr()
until((addr ~= nil) or (count > 100))
if (addr == nil) then
  print("No more addresses.")
else
  print(addr:byte(1,8))
  crc = ow.crc8(string.sub(addr,1,7))
  if (crc == addr:byte(8)) then
    if ((addr:byte(1) == 0x10) or (addr:byte(1) == 0x28)) then
      print("Device is a DS18S20 family device.")
        repeat
          ow.reset(pin)
          ow.select(pin, addr)
          ow.write(pin, 0x44, 1)
          tmr.delay(1000000)
          present = ow.reset(pin)
          ow.select(pin, addr)
          ow.write(pin,0xBE,1)
          print("P="..present)  
          data = nil
          data = string.char(ow.read(pin))
          for i = 1, 8 do
            data = data .. string.char(ow.read(pin))
          end
          print(data:byte(1,9))
          crc = ow.crc8(string.sub(data,1,8))
          print("CRC="..crc)
          if (crc == data:byte(9)) then
             t = (data:byte(1) + data:byte(2) * 256) * 625
             t1 = t / 10000
             t2 = t % 10000
             print("Temperature="..t1.."."..t2.."Centigrade")
          end                   
          tmr.wdclr()
        until false
    else
      print("Device family is not recognized.")
    end
  else
    print("CRC is not valid!")
  end
end
```

####See also
**-**   []()



**-** [Back to Index](#index)


## ow.write()
####Description
Write a byte. If 'power' is 1 then the wire is held high at the end for parasitically powered devices. You are responsible for eventually depowering it by calling depower() or doing another read or write. <br />

####Syntax
ow.write(pin, v, power)

####Parameters
pin:  1~12, IO index <br />
v:  byte to be written to salve device <br />
power:  1 for wire being held high for parasitically powered devices.

####Returns
nil

####Example

####See also
**-**   []()


**-** [Back to Index](#index)


## ow.write_bytes()
####Description
Write multi bytes. If 'power' is 1 then the wire is held high at the end for parasitically powered devices. You are responsible for eventually depowering it by calling depower() or doing another read or write. <br />

####Syntax
ow.write_bytes(pin, buf, power)

####Parameters
pin:  1~12, IO index <br />
buf:  string to be written to salve device <br />
power:  1 for wire being held high for parasitically powered devices.

####Returns
nil

####Example

####See also
**-**   []()


**-** [Back to Index](#index)


## ow.read()
####Description
read a byte.  <br />

####Syntax
ow.read(pin)

####Parameters
pin:  1~12, IO index <br />

####Returns
byte read from slave device.

####Example

####See also
**-**   []()



**-** [Back to Index](#index)


## ow.read_bytes()
####Description
read multi bytes. <br />

####Syntax
ow.read_bytes(pin, size)

####Parameters
pin:  1~12, IO index <br />
size:  number of bytes to be read from slave device.<br />

####Returns
string: bytes read from slave device.

####Example

####See also
**-**   []()


**-** [Back to Index](#index)


## ow.depower()
####Description
Stop forcing power onto the bus. You only need to do this if you used the 'power' flag to ow.write() or used a ow.write_bytes() and aren't about to do another read or write.<br />

####Syntax
ow.depower(pin)

####Parameters
pin:  1~12, IO index <br />

####Example

####Returns
nil

####See also
**-**   []()


**-** [Back to Index](#index)


## ow.reset_search()
####Description
Clear the search state so that it will start from the beginning again.<br />

####Syntax
ow.reset_search(pin)

####Parameters
pin:  1~12, IO index <br />

####Returns
nil

####Example

####See also
**-**   []()


**-** [Back to Index](#index)


## ow.target_search()
####Description
Setup the search to find the device type 'family_code' on the next call to ow.search() if it is present.<br />

####Syntax
ow.target_search(pin, family_code)

####Parameters
pin:  1~12, IO index <br />
family_code:  byte for family code.

####Returns
nil

####Example

####See also
**-**   []()


**-** [Back to Index](#index)


## ow.search()
####Description
Look for the next device. <br />

####Syntax
ow.search(pin)

####Parameters
pin:  1~12, IO index <br />

####Returns
if succeed return a string length of 8, which contain the rom code of slave device. <br />
if failed in searching next device return nil.

####Example

####See also
**-**   []()


**-** [Back to Index](#index)


## ow.crc8()
####Description
Compute a Dallas Semiconductor 8 bit CRC, these are used in the ROM and scratchpad registers. <br />

####Syntax
ow.crc8(buf)

####Parameters
buf: string value, data to be calculated check sum in string. <br />

####Returns
crc result in byte.

####Example

####See also
**-**   []()


**-** [Back to Index](#index)


## ow.check_crc16()
####Description
Compute the 1-Wire CRC16 and compare it against the received CRC. <br />

####Syntax
ow.check_crc16(buf, inverted_crc0, inverted_crc1, crc)

####Parameters
buf: string value, data to be calculated check sum in string. <br />
inverted_crc0:  LSB of received CRC. <br />
inverted_crc1:  MSB of received CRC. <br />
crc:  crc starting value (optional)

####Returns
bool: true, if the CRC matches; false for dismatches.

####Example

####See also
**-**   []()


**-** [Back to Index](#index)


## ow.crc16()
####Description
Compute a Dallas Semiconductor 16 bit CRC.  This is required to check the integrity of data received from many 1-Wire devices.  Note that the CRC computed here is **not** what you'll get from the 1-Wire network, for two reasons:<br />
    1) The CRC is transmitted bitwise inverted.<br />
    2) Depending on the endian-ness of your processor, the binary representation of the two-byte return value may have a different byte order than the two bytes you get from 1-Wire. <br />

####Syntax
ow.crc16(buf, crc)

####Parameters
buf:  string value, data to be calculated check sum in string. <br />
crc:  crc starting value (optional)

####Returns
return The CRC16, as defined by Dallas Semiconductor.

####Example

####See also
**-**   []()

**-** [Back to Index](#index)


#bit module


##CONSTANT
none


## bit.bnot()
####Description
Bitwise negation, equivalent to ~value in C.<br />

####Syntax
bit.bnot(value)

####Parameters
value: the number to negate.

####Returns
number: the bitwise negated value of the number.

####Example

####See also
**-**   []()

**-** [Back to Index](#index)


## bit.band()
####Description
Bitwise AND, equivalent to val1 & val2 & ... & valn in C.<br />

####Syntax
bit.band(val1, val2, ... valn)

####Parameters
val1: first AND argument.<br />
val2: second AND argument.<br />
valn: nth AND argument.

####Returns
number: the bitwise AND of all the arguments.

####Example

####See also
**-**   []()


**-** [Back to Index](#index)


## bit.bor()
####Description
Bitwise OR, equivalent to val1 | val2 | ... | valn in C.<br />

####Syntax
bit.bor(val1, val2, ... valn)

####Parameters
val1: first OR argument.<br />
val2: second OR argument.<br />
valn: nth OR argument.

####Returns
number: the bitwise OR of all the arguments.

####Example

####See also
**-**   []()


**-** [Back to Index](#index)


## bit.bxor()
####Description
Bitwise XOR, equivalent to val1 ^ val2 ^ ... ^ valn in C.<br />

####Syntax
bit.bxor(val1, val2, ... valn)

####Parameters
val1: first XOR argument.<br />
val2: second XOR argument.<br />
valn: nth XOR argument.

####Returns
number: the bitwise XOR of all the arguments.

####Example

####See also
**-**   []()


**-** [Back to Index](#index)


## bit.lshift()
####Description
Left-shift a number, equivalent to value << shift in C.<br />

####Syntax
bit.lshift(value, shift)

####Parameters
value: the value to shift.<br />
shift: positions to shift.

####Returns
number: the number shifted left

####Example

####See also
**-**   []()

**-** [Back to Index](#index)


## bit.rshift()
####Description
Logical right shift a number, equivalent to ( unsigned )value >> shift in C.<br />

####Syntax
bit.rshift(value, shift)

####Parameters
value: the value to shift.<br />
shift: positions to shift.

####Returns
number: the number shifted right (logically).

####Example

####See also
**-**   []()


**-** [Back to Index](#index)


## bit.arshift()
####Description
Arithmetic right shift a number equivalent to value >> shift in C.<br />

####Syntax
bit.arshift(value, shift)

####Parameters
value: the value to shift.<br />
shift: positions to shift.

####Returns
number: the number shifted right (arithmetically).

####Example

####See also
**-**   []()


**-** [Back to Index](#index)


## bit.bit()
####Description
Generate a number with a 1 bit (used for mask generation). Equivalent to 1 << position in C.<br />

####Syntax
bit.bit(position)

####Parameters
position: position of the bit that will be set to 1.

####Returns
number: a number with only one 1 bit at position (the rest are set to 0).

####Example

####See also
**-**   []()


**-** [Back to Index](#index)


## bit.set()
####Description
Set bits in a number.<br />

####Syntax
bit.set(value, pos1, pos2, ..., posn)

####Parameters
value: the base number.<br />
pos1: position of the first bit to set.<br />
pos2: position of the second bit to set.<br />
posn: position of the nth bit to set.

####Returns
number: the number with the bit(s) set in the given position(s).

####Example

####See also
**-**   []()


**-** [Back to Index](#index)


## bit.clear()
####Description
Clear bits in a number.<br />

####Syntax
bit.clear(value, pos1, pos2, ..., posn)

####Parameters
value: the base number.<br />
pos1: position of the first bit to clear.<br />
pos2: position of the second bit to clear.<br />
posn: position of thet nth bit to clear.

####Returns
number: the number with the bit(s) cleared in the given position(s).

####Example

####See also
**-**   []()


**-** [Back to Index](#index)


## bit.isset()
####Description
Test if a given bit is set.<br />

####Syntax
bit.isset(value, position)

####Parameters
value: the value to test.<br />
position: bit position to test.

####Returns
boolean: true if the bit at the given position is 1, false otherwise.

####Example

####See also
**-**   []()


**-** [Back to Index](#index)


## bit.isclear()
####Description
Test if a given bit is cleared.<br />

####Syntax
bit.isclear(value, position)

####Parameters
value: the value to test.<br />
position: bit position to test.

####Returns
boolean: true if the bit at the given position is 0, false othewise.

####Example

####See also
**-**   []()

**-** [Back to Index](#index)

#spi module
##CONSTANT
MASTER, SLAVE, CPHA_LOW, CPHA_HIGH, CPOL_LOW, CPOL_HIGH, DATABITS_8, DATABITS_16


## spi.setup()
####Description
setup spi configuration.<br />

####Syntax
spi.setup( id, mode, cpol, cpha, databits, clock )

####Parameters
id: spi id number.<br />
mode: MASTER or SLAVE(not supported yet).<br />
cpol: CPOL_LOW or CPOL_HIGH, clock polarity.<br />
cpha: CPHA_HIGH or CPHA_LOW, clock phase.<br />
databits: DATABITS_8 or DATABITS_16.<br />
clock: spi clock (not supported yet).

####Returns
number: 1.

####Example

####See also
**-**   []()

**-** [Back to Index](#index)


## spi.send()
####Description
send data to spi.<br />

####Syntax
wrote = spi.send( id, data1, [data2], ..., [datan] )

####Parameters
id: spi id number.<br />
data: data can be either a string, a table or an 8-bit number

####Returns
number: bytes writen count.

####Example

####See also
**-**   []()

**-** [Back to Index](#index)


## spi.recv()
####Description
recv data from spi.<br />

####Syntax
read = spi.recv( id, size )

####Parameters
id: spi id number.<br />
size: data size want to read.

####Returns
string: string bytes read from spi.

####Example

####See also
**-**   []()

**-** [Back to Index](#index)

#mqtt module
##CONSTANT


## mqtt.Client()
####Description
Create a MQTT client.
The client adheres to version 3.1.1 of the MQTT protocol, make sure that your broker supports and is correctly configured for version 3.1.1 of the MQTT protocol. The client is incompatible with brokers running version 3.1 of the MQTT protocol.


####Syntax
mqtt.Client(clientid, keepalive, user, pass)

####Parameters
clientid: the client id.<br />
keepalive: keepalive second, a number.<br />
user: user name, a string.<br />
pass: user password, a string.

####Returns
mqtt client.

####Example
```lua
-- init mqtt client with keepalive timer 120sec
m = mqtt.Client("clientid", 120, "user", "password")

-- setup Last Will and Testament (optional)
-- Broker will publish a message with qos = 0, retain = 0, data = "offline" 
-- to topic "/lwt" if client don't send keepalive packet
m:lwt("/lwt", "offline", 0, 0)

m:on("connect", function(con) print ("connected") end)
m:on("offline", function(con) print ("offline") end)

-- on publish message receive event
m:on("message", function(conn, topic, data) 
  print(topic .. ":" ) 
  if data ~= nil then
    print(data)
  end
end)

-- for secure: m:connect("192.168.11.118", 1880, 1)
m:connect("192.168.11.118", 1880, 0, function(conn) print("connected") end)

-- subscribe topic with qos = 0
m:subscribe("/topic",0, function(conn) print("subscribe success") end)

-- publish a message with data = hello, QoS = 0, retain = 0
m:publish("/topic","hello",0,0, function(conn) print("sent") end)

m:close();
-- you can call m:connect again
```
####See also
**-**   []()

**-** [Back to Index](#index)

#mqtt client module


## mqtt.client:lwt()
####Description
setup Last Will and Testament (optional)<br />
Broker will publish a message with qos = 0, retain = 0, data = "offline" <br />
to topic "/lwt" if client don't send keepalive packet.

####Syntax
mqtt:lwt(topic, message, qos, retain)

####Parameters
topic: the topic to publish to, String.<br />
message: the message to publish, Buffer or String.<br />
qos: qos level, default 0.<br />
retain: retain flag, default 0.

####Returns
nil.

####Example

####See also
**-**   []()

**-** [Back to Index](#index)

## mqtt.client:connect()
####Description
Connects to the broker specified by the given host, port, and secure options

####Syntax
mqtt:connect( host, port, secure, function(client) )

####Parameters
host: host domain or ip, string.<br />
port: number, broker port.<br />
secure: 0 or 1, default 0.<br />
function(client): when connected, call this function.

####Returns
nil.

####Example

####See also
**-**   []()

**-** [Back to Index](#index)


## mqtt.client:close()
####Description
close connection to the broker.

####Syntax
mqtt:close()

####Parameters
nil

####Returns
nil.

####Example

####See also
**-**   []()

**-** [Back to Index](#index)


## mqtt.client:publish()
####Description
Publish a message

####Syntax
mqtt:publish( topic, payload, qos, retain, function(client) )

####Parameters
topic: the topic to publish to, string<br />
message: the message to publish, string<br />
qos: qos level, default 0<br />
retain: retain flag, default 0<br />
function(client): callback fired when PUBACK received.<br />

####Returns
nil.

####Example

####See also
**-**   []()

**-** [Back to Index](#index)


## mqtt.client:subscribe()
####Description
Subscribe to a topic or topics

####Syntax
mqtt:subscribe(topic, qos, function(client, topic, message))

####Parameters
topic: a string topic to subscribe to<br />
qos: qos subscription level, default 0<br />
function(client, topic, message): callback fired when message received.<br />

####Returns
nil.

####Example

####See also
**-**   []()

**-** [Back to Index](#index)


## mqtt.client:on()
####Description
register callback function to event.

####Syntax
mqtt:on(event, function(client, [topic], [message]))

####Parameters
event: string, which can be: "connect", "message", "offline"<br />
function cb(client, [topic], [message]): callback function. The first param is the client.<br />
If event is "message",  the 2nd and 3rd param are received topic and message in string.

####Returns
nil.

####Example

####See also
**-**   []()
#WS2812 Module

<a id="ws2812_writergb"></a>
## ws2812.writergb()
####Description
Send the RGB Data in 8bits to WS2812

####Syntax
ws2812.writergb(pin, string.char(R1,G1,B1(,R2,G2,B2...)) )

####Parameters
pin = Supported all the PINs(0,1,2...)<br />
R1 = The first WS2812 though the line's Red Channel's Parameters（0-255）<br />
G1 = The first WS2812 though the line's Green Channel's Parameters（0-255） <br />
B1 = The first WS2812 though the line's Blue Channel's Parameters（0-255） <br />
... You can connect a lot of WS2812...<br />
R2,G2,B2 is the next WS2812's Red, Green and Blue Channel's Parameters <br />

####Return
nil

<a id="cjson_encode"></a>
## cjson.encode()
####Description
Encode table to json string

####Syntax
cjson.encode(table)

####Parameters
table = data to encode<br />


####Return
json string

####Example
```lua
print(cjson.encode({key="value"}))
```

<a id="cjson_decode"></a>
## cjson.decode()
####Description
Decode json string to table

####Syntax
cjson.decode(s)

####Parameters
s = string to decode<br />

####Return
Lua table

####Example
```lua
t= cjson.decode("{\"key\":\"value\"}")
for k,v in pairs(t) do print(k,v) end
```

**-** [Back to Index](#index)


#Crypto Module
<a id="crypto_hash"></a>
## crypto.hash()
####Description
Compute a cryptographic hash of a Lua string.

####Syntax
digest = crypto.hash(algo, str)

####Parameters
algo = hash algorithm to use, case insensitive string <br />
str = data to calculate the hash for<br />

Supported hash algorithms are:
  - MD2 (not available by default, has to be explicitly enabled in user_config.h)
  - MD5
  - SHA1
  - SHA256, SHA384, SHA512 (unless disabled in user_config.h)

####Return
A binary string containing the message digest. To obtain the textual version (ASCII hex characters), please use [crypto.toHex()](#crypto_tohex).

####Example
```lua
print(crypto.toHex(crypto.hash("sha1","abc")))
```

<a id="crypto_hmac"></a>
## crypto.hmac()
####Description
Compute a HMAC (Hashed Message Authentication Code) signature for a Lua string.

####Syntax
signature = crypto.hmac(algo, str, key)

####Parameters
algo = hash algorithm to use, case insensitive string <br />
str = data to calculate the hash for<br />
key = key to use for signing, may be a binary string<br />

Supported hash algorithms are:
  - MD2 (not available by default, has to be explicitly enabled in user_config.h)
  - MD5
  - SHA1
  - SHA256, SHA384, SHA512 (unless disabled in user_config.h)

####Return
A binary string containing the HMAC signature. Use [crypto.toHex()](#crypto_tohex) to obtain the textual version.

####Example
```lua
print(crypto.toHex(crypto.hmac("sha1","abc","mysecret")))
```

<a id="crypto_mask"></a>
## crypto.mask()
####Description
Applies an XOR mask to a Lua string.

####Syntax
masked = crypto.mask (message, mask)

####Parameters
message = message to mask<br />
mask = the mask to apply, repeated if shorter than the message<br />

####Return
The masked message, as a binary string. Use [crypto.toHex()](#crypto_tohex) to get a textual representation of it.

####Example
```lua
print(crypto.toHex(crypto.mask("some message to obscure","X0Y7")))
```

<a id="crypto_tohex"></a>
## crypto.toHex()
####Description
Provides an ASCII hex representation of a (binary) Lua string. Each byte in the input string is represented as two hex characters in the output.

####Syntax
hexstr = crypto.toHex(binary)

####Parameters
binary = input string to get hex representation for<br />

####Return
An ASCII hex string.

####Example
```lua
print(crypto.toHex(crypto.hash("sha1","abc")))
```

<a id="crypto_tobase64"></a>
## crypto.toBase64()
####Description
Provides a Base64 representation of a (binary) Lua string.

####Syntax
b64 = crypto.toBase64(binary)

####Parameters
binary = input string to Base64 encode<br />

####Return
A Base64 encoded string.

####Example
```lua
print(crypto.toBase64(crypto.hash("sha1","abc")))
```

**-** [Back to Index](#index)


#u8g module
##CONSTANT
u8g.DRAW_UPPER_RIGHT, u8g.DRAW_UPPER_LEFT, u8g.DRAW_LOWER_RIGHT, u8g.DRAW_LOWER_LEFT, u8g.DRAW_ALL,
u8g.MODE_BW, u8g.MODE_GRAY2BIT

u8g.font_6x10, ...

<a id="u8g_ssd1306_128x64_i2c"></a>
## u8g.ssd1306_128x64_i2c()
####Description
Initialize an SSD1306 128x64 display via I2C.

####Syntax
u8g.ssd1306_128x64_i2c(sla)

####Parameters
sla: I2C slave address.

####Returns
u8g display.

####Example
```lua
sda = 5
scl = 6
i2c.setup(0, sda, scl, i2c.SLOW)

sla = 0x3c
disp = u8g.ssd1306_128x64_i2c(sla)
```
####See also

**-** [Back to Index](#index)

<a id="u8g_ssd1306_128x64_spi"></a>
## u8g.ssd1306_128x64_spi()
####Description
Initialize an SSD1306 128x64 display via SPI.

####Syntax
u8g.ssd1306_128x64_spi(cs, dc, res)

####Parameters
cs: GPIO pin for /CS.<br />
dc: GPIO pin for DC.<br />
res: GPIO pin for /RES.

####Returns
u8g display.

####Example
```lua
spi.setup(1, spi.MASTER, spi.CPOL_LOW, spi.CPHA_LOW, spi.DATABITS_8, 0)

cs  = 8 -- GPIO15, pull-down 10k to GND
dc  = 4 -- GPIO2
res = 0 -- GPIO16, RES is optional YMMV
disp = u8g.ssd1306_128x64_spi(cs, dc, res)
```
####See also

**-** [Back to Index](#index)

#u8g display sub-module
The Lua bindings for this library closely follow u8glib's object oriented C++ API.
Visit the [u8glib homepage](https://code.google.com/p/u8glib/) for technical details.

<a id="u8gdisp_drawBitmap"></a>
## u8g.disp:drawBitmap()
####Description
Draw a bitmap at the specified x/y position (upper left corner of the bitmap).
Parts of the bitmap may be outside the display boundaries. The bitmap is specified by the array bitmap. A cleared bit means: Do not draw a pixel. A set bit inside the array means: Write pixel with the current color index. For a monochrome display, the color index 0 will usually clear a pixel and the color index 1 will set a pixel.

####Syntax
disp.drawBitmap(x, y, cnt, h, bitmap)

####Parameters
x: X-position (left position of the bitmap).<br />
y: Y-position (upper position of the bitmap).<br />
cnt: Number of bytes of the bitmap in horizontal direction. The width of the bitmap is cnt*8.<br />
h: Height of the bitmap.<br />
bitmap: Bitmap data supplied as string.

####Returns
nil

####Example
`lua_examples/u8glib/u8g_bitmaps.lua`

####See also
[u8glib drawBitmap()](https://code.google.com/p/u8glib/wiki/userreference#drawBitmap)

**-** [Back to Index](#index)

<a id="u8gdisp_drawXBM"></a>
## u8g.disp:drawXBM()
####Description
Draw a XBM Bitmap. Position (x,y) is the upper left corner of the bitmap.
XBM contains monochrome, 1-bit bitmaps. This procedure only draws pixel values 1. The current color index is used for drawing (see setColorIndex). Pixel with value 0 are not drawn (transparent).

Bitmaps and XBMs are supplied as strings to `drawBitmap()` and `drawXBM()`. This off-loads all data handling from the u8g module to generic methods for binary files. In contrast to the source code based inclusion of XBMs into u8glib, it's required to provide precompiled binary files. This can be performed online with [Online-Utility's Image Converter](http://www.online-utility.org/image_converter.jsp): Convert from XBM to MONO format and upload the binary result with [nodemcu-uploader.py](https://github.com/kmpm/nodemcu-uploader).

####Syntax
disp.drawXBM(x, y, w, h, bitmap)

####Parameters
x: X-position (left position of the bitmap).<br />
y: Y-position (upper position of the bitmap).<br />
w: Width of the bitmap.<br />
h: Height of the bitmap.<br />
bitmap: XBM data supplied as string.

####Returns
nil

####Example
`lua_examples/u8glib/u8g_bitmaps.lua`

####See also
[u8glib drawXBM()](https://code.google.com/p/u8glib/wiki/userreference#drawXBM)

**-** [Back to Index](#index)

<a id="u8gdisp_setFont"></a>
## u8g.disp:setFont()
####Description
u8glib comes with a wide range of fonts for small displays.
Since they need to be compiled into the firmware image, you'd need to include them in
`app/include/u8g_config.h` and recompile. Simply add the desired fonts to the font table:
```c
#define U8G_FONT_TABLE \
    U8G_FONT_TABLE_ENTRY(font_6x10)  \
    U8G_FONT_TABLE_ENTRY(font_chikita)
```
They'll be available as `u8g.<font_name>` in Lua.

####Syntax
disp.setFont(font)

####Parameters
font: Constant to indentify pre-compiled font.

####Returns
nil

####Example
```lua
disp:setFont(u8g.font_6x10)
```

####See also
[u8glib setFont()](https://code.google.com/p/u8glib/wiki/userreference#setFont)

**-** [Back to Index](#index)

#dht module
##CONSTANT
dht.OK, dht.ERROR_CHECKSUM, dht.ERROR_TIMEOUT<br />
* dht.OK is 0, dht.ERROR_CHECKSUM is 1, dht.ERROR_TIMEOUT is 2

<a id="dhtread"></a>
## dht.read()
####Description
Read all kinds of dht sensors, including dht11, 21, 22, 33, 44 humidity temperature combo sensor.

####Syntax
dht.read(pin)

####Parameters
pin: pin number of dht sensor (can't be 0), type is number<br />

####Return
integer of status, number of temperature, humidity, decimial of temperature, decimial of humidity.<br />
status is integer, temperature, humidity, decimial of temperature, decimial of humidity is number.
*Note: If using float firmware, the temperature, humidity already with decimial. 

####Example
```lua

pin = 5
status,temp,humi,temp_decimial,humi_decimial = dht.read(pin)
if( status == dht.OK ) then
  -- Integer firmware using this example
  print(     
    string.format(
      "DHT Temperature:%d.%03d;Humidity:%d.%03d\r\n",
      math.floor(temp),
      temp_decimial,
      math.floor(humi),
      humi_decimial
    )
  )
  -- Float firmware using this example
  print("DHT Temperature:"..temp..";".."Humidity:"..humi)
elseif( status == dht.ERROR_CHECKSUM ) then
  print( "DHT Checksum error." );
elseif( status == dht.ERROR_TIMEOUT ) then
  print( "DHT Time out." );
end

```

<a id="dhtread11"></a>
## dht.read11()
####Description
Read dht11 humidity temperature combo sensor.

####Syntax
dht.read11(pin)

####Parameters
pin: pin number of dht sensor (can't be 0), type is number<br />

####Return
integer of status, number of temperature, humidity, decimial of temperature, decimial of humidity.<br />
status is integer, temperature, humidity, decimial of temperature, decimial of humidity is number.
*Note: If using float firmware, the temperature, humidity already with decimial. 

####Example
```lua

pin = 5
status,temp,humi,temp_decimial,humi_decimial = dht.read11(pin)
if( status == dht.OK ) then
  -- Integer firmware using this example
  print(     
    string.format(
      "DHT Temperature:%d.%03d;Humidity:%d.%03d\r\n",
      math.floor(temp),
      temp_decimial,
      math.floor(humi),
      humi_decimial
    )
  )
  -- Float firmware using this example
  print("DHT Temperature:"..temp..";".."Humidity:"..humi)
elseif( status == dht.ERROR_CHECKSUM ) then
  print( "DHT Checksum error." );
elseif( status == dht.ERROR_TIMEOUT ) then
  print( "DHT Time out." );
end

```

<a id="dhtreadxx"></a>
## dht.readxx()
####Description
Read all kinds of dht sensors, except dht11.

####Syntax
dht.readxx(pin)

####Parameters
pin: pin number of dht sensor (can't be 0), type is number<br />

####Return
integer of status, number of temperature, humidity, decimial of temperature, decimial of humidity.<br />
status is integer, temperature, humidity, decimial of temperature, decimial of humidity is number.
*Note: If using float firmware, the temperature, humidity already with decimial. 

####Example
```lua

pin = 5
status,temp,humi,temp_decimial,humi_decimial = dht.readxx(pin)
if( status == dht.OK ) then
  -- Integer firmware using this example
  print(     
    string.format(
      "DHT Temperature:%d.%03d;Humidity:%d.%03d\r\n",
      math.floor(temp),
      temp_decimial,
      math.floor(humi),
      humi_decimial
    )
  )
  -- Float firmware using this example
  print("DHT Temperature:"..temp..";".."Humidity:"..humi)
elseif( status == dht.ERROR_CHECKSUM ) then
  print( "DHT Checksum error." );
elseif( status == dht.ERROR_TIMEOUT ) then
  print( "DHT Time out." );
end

```

**-** [Back to Index](#index)