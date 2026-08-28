---
layout: post
title: "lazarus用modbus"
date: "2024-06-02"
categories:: ["计算机语言", "lazarus"]
---

要点；

- pascalSCADA安装，要本地安装（pascalscada_v0）：且需要先安装如下3个
  - ZeosLib : 要本地安装，安装8.0版本的。
  - BGRABitmap
  - BGRAControls
- 使用
  - SerialPortDriver ： 串口相关，主要设置串口名称，波特率等。
  - ModBusRTUDriver ：modbus的串口驱动
    - CommunicationPort : 通过哪个串口
  - PLCTagNumber ： modbus的一个数字，通常对应固定数量的寄存器
    - protocolDriver ： 哪个驱动的
    - ScaleProcessor :  转换器的
    - TagType : 设置数据类型，可以设置整数或者浮点数等。
    - MemAddress : 寄存器的地址
    - MemReadFunction : 读的功能号,
    - MemWriteFunction : 写的功能号。
    - PLCStation ： 从机地址。
  - HMILabel ： 这个可以显示只读的数据
    - PLCTag ： 对应上边的PLCTagNumber
    - Prefix ： 前缀
  - HMIAlarmLogger , 日志输出到数据库中
    -  属性
      - AsyncDbConnection ：数据库连接，控件类型是HMIDBConnection
      - AlarmMessages : 里边可以定制寄存器选项是什么的时候输出什么警报信息
    - 事件
      - OnIncomingAlarm : 参数中有AlarmIncommingSQL，这个插入的sql
      - 其他事件同理，都是设置sql
  - HMIControlDislocatorAnimation ： 根据plc的值等比例移动控件的
  - HMIDBConnection ： 数据库连接，主要用在HMIAlarmLogger和HMIEventLogger上。
  - HMAnimation ： 可以根据plc的值更改图形
  - HMIFlowVectorControl ： 功能同上，不过上边的是显示图像，而这个是显示svg，且可以更改svg的内容
  - pascalSCADA Utils : 包括多个控件，是数值变换的，比如等比例放大缩小之类的。
  - pascalSCADA Tags : plc的数据对应，支持struct类型

关于功能号的
|类型|读|写|
|--|--|--|
|Digital inputs|2|0|
|Coils (digital outputs)|1|5(TPLCTagNumber)<br>15(TPLCTagNumber，TPLCBlock，TPLCStruct，TPLCString)|
|Registers|3|6(TPLCTagNumber)<br>16(TPLCTagNumber，TPLCBlock，TPLCStruct，TPLCString)|
|Analog registers (analog inputs)|4|0|
|Device status|7|0|


 

发现swap的选项，如果大于一个字节，比如2字节，4字节之类的可以用Swap来交换。 比如默认情况下，如果是2个寄存器，我需要将swapWord设置为真，表示两个字之间交换。
