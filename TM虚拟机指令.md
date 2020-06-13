## 过程
代码生成器生成TM指令序列后(文本), TM虚拟机加载指令序列并执行。

## TM虚拟机的结构
组成：只读指令存储区，数据区，8个通用寄存器。默认情况下只读指令区大小为 1024 * 4 * 32Byte = 128KB. 数据区默认大小为 1024 * 32Byte = 32KB. 
8个寄存器，编号从0~7, 其中7号寄存器是
## 指令
分为: RR, RM, 每一类指令的格式不一样。

### RR:
也即是课本上的RO指令。
格式:`opcode r, s, t`, rst三者都为寄存器。
* "HALT", halt, operands are ignored
* "IN",  read into reg(r); s and t are ignored
* "OUT", write from reg(r), s and t are ignored
* "ADD", reg(r) = reg(s)+reg(t)
* "SUB", reg(r) = reg(s)-reg(t)
* "MUL", reg(r) = reg(s)*reg(t)
* "DIV", reg(r) = reg(s)/reg(t)
* "????"
### RM: 
格式: `opcode r, d(s)`
* "LD", reg(r) = mem(d+rge(s)), mem -> reg
* "ST", mem(d+reg(s)) = reg(r), reg -> mem
* "????"
格式: `opcode r, d(s)`
* "LDA", reg(r) = d+reg(s)
* "LDC", reg(r) = d ; reg(s) is ignored, 加载常数到寄存器
* "JLT", if reg(r)<0 then reg(7) = d+reg(s)
* "JLE", if reg(r)<=0 then reg(7) = d+reg(s)
* "JGT", if reg(r)>0 then reg(7) = d+reg(s)
* "JGE", if reg(r)>=0 then reg(7) = d+reg(s)
* "JEQ", if reg(r)==0 then reg(7) = d+reg(s)
* "JNE", if reg(r)!=0 then reg(7) = d+reg(s)
* "????"



