# 06_CPU与控制器

## CPU 功能与组成

![CPU 功能与组成图示](Attachments/CPU-1780141682181.webp)

CPU 完成取指、译码和执行指令，具体功能包括程序控制、操作控制、时序控制、异常和中断处理。

`CPU = 控制器 + 运算器`

### 寄存器

- MAR 保存 CPU 访问主存的单元地址。
- MDR 存放待写入主存的数据。

![寄存器图示](Attachments/%E6%9C%AA%E5%91%BD%E5%90%8D%206-1780213450287.webp)

### 运算器与控制器

![运算器与控制器图示](Attachments/CPU-1780142880840.webp)

![运算器与控制器图示](Attachments/CPU-1780143086056.webp)

![运算器与控制器图示](Attachments/CPU-1780801915779.webp)

## CPU 内部单总线数据通路

![CPU 内部单总线数据通路图示](Attachments/%E6%95%B0%E6%8D%AE%E9%80%9A%E8%B7%AF-1780650795493.webp)

![CPU 内部单总线数据通路图示](Attachments/%E6%95%B0%E6%8D%AE%E9%80%9A%E8%B7%AF-1780651049941.webp)

ALU 的两个输入端不能同时直接连接到单总线上，否则会接收到相同的数据；需要设置暂存器保存其中一个输入。

![CPU 内部单总线数据通路图示](Attachments/%E6%95%B0%E6%8D%AE%E9%80%9A%E8%B7%AF-1780651181409.webp)

## CU 控制单元

![CU 控制单元图示](Attachments/%E6%95%B0%E6%8D%AE%E9%80%9A%E8%B7%AF-1780651419469.webp)

![CU 控制单元图示](Attachments/%E6%95%B0%E6%8D%AE%E9%80%9A%E8%B7%AF-1780652622153.webp)

### 译码器和选择器

![译码器和选择器图示](Attachments/%E6%95%B0%E6%8D%AE%E9%80%9A%E8%B7%AF-1780653613116.webp)

![译码器和选择器图示](Attachments/%E6%95%B0%E6%8D%AE%E9%80%9A%E8%B7%AF-1780653771977.webp)

![译码器和选择器图示](Attachments/%E6%95%B0%E6%8D%AE%E9%80%9A%E8%B7%AF-1780653866078.webp)

## 微程序控制器

![微程序控制器图示](Attachments/%E5%BE%AE%E7%A8%8B%E5%BA%8F%E6%8E%A7%E5%88%B6%E5%99%A8-1780471860840.webp)

### 基本概念

控制存储器 CM/CS 通常采用非易失性的 ROM，并支持随机存取。

![基本概念图示](Attachments/%E5%BE%AE%E7%A8%8B%E5%BA%8F%E6%8E%A7%E5%88%B6%E5%99%A8-1780472222750.webp)

### 基本组成

![基本组成图示](Attachments/%E5%BE%AE%E7%A8%8B%E5%BA%8F%E6%8E%A7%E5%88%B6%E5%99%A8-1780472369129.webp)

![基本组成图示](Attachments/%E5%BE%AE%E7%A8%8B%E5%BA%8F%E6%8E%A7%E5%88%B6%E5%99%A8-1780472680696.webp)

![基本组成图示](Attachments/%E5%BE%AE%E7%A8%8B%E5%BA%8F%E6%8E%A7%E5%88%B6%E5%99%A8-1780472718301.webp)

### 微指令的格式和编码方式

![微指令的格式和编码方式图示](Attachments/%E5%BE%AE%E7%A8%8B%E5%BA%8F%E6%8E%A7%E5%88%B6%E5%99%A8-1780802172506.webp)

![微指令的格式和编码方式图示](Attachments/%E5%BE%AE%E7%A8%8B%E5%BA%8F%E6%8E%A7%E5%88%B6%E5%99%A8-1780472884908.webp)

![微指令的格式和编码方式图示](Attachments/%E5%BE%AE%E7%A8%8B%E5%BA%8F%E6%8E%A7%E5%88%B6%E5%99%A8-1780472933223.webp)

![微指令的格式和编码方式图示](Attachments/%E5%BE%AE%E7%A8%8B%E5%BA%8F%E6%8E%A7%E5%88%B6%E5%99%A8-1780472975917.webp)

![微指令的格式和编码方式图示](Attachments/%E5%BE%AE%E7%A8%8B%E5%BA%8F%E6%8E%A7%E5%88%B6%E5%99%A8-1780473135020.webp)

### 微指令编码题型

![微指令编码题型图示](Attachments/%E5%BE%AE%E7%A8%8B%E5%BA%8F%E6%8E%A7%E5%88%B6%E5%99%A8-1780800181269.webp)
