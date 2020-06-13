## 过程
代码生成器生成TM指令序列后(文本), TM虚拟机加载指令序列并执行。

##

## 指令
分为三类: RR, RM, RA:
格式:` `
### RR:
* "HALT", halt, operands are ignored
* "IN",  read into reg(r); s and t are ignored
* "OUT", write from reg(r), s and t are ignored
* "ADD", reg(r) = reg(s)+reg(t)
* "SUB", reg(r) = reg(s)-reg(t)
* "MUL", reg(r) = reg(s)*reg(t)
* "DIV", reg(r) = reg(s)/reg(t)
* "????"
### RM: 
* "LD", reg(r) = mem(d+rge(s)), mem -> reg
* "ST", mem(d+reg(s)) = reg(r), reg -> mem
* "????"
### RA: 
* "LDA", reg(r) = d+reg(s)
* "LDC", reg(r) = d ; reg(s) is ignored
* "JLT", if reg(r)<0 then reg(7) = d+reg(s)
* "JLE", if reg(r)<=0 then reg(7) = d+reg(s)
* "JGT", if reg(r)>0 then reg(7) = d+reg(s)
* "JGE", if reg(r)>=0 then reg(7) = d+reg(s)
* "JEQ", if reg(r)==0 then reg(7) = d+reg(s)
* "JNE", if reg(r)!=0 then reg(7) = d+reg(s)
* "????"



