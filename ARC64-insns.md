Mnemonic  |  Type        | short     |  predicated  |normal      
----------|--------------|-----------|--------------|------------
abs       |  ARITH       |           |              |            
absl      |  ARITH       | N.A.      |              |            
abss      |  ARITH       |           |              |            
adc       |  ARITH       |           |              |           0
adcl      |  ARITH       | N.A.      |              |           1
adcs      |  ARITH       |           |              |            
add       |  ARITH       |           |             1|           1
add1      |  ARITH       |           | 1            |           1
add1l     |  ARITH       | N.A.      |              |           1
add2      |  ARITH       |           | 1            |           1
add2l     |  ARITH       | N.A.      |              |           1
add3      |  ARITH       |           | 1            |           1
add3l     |  ARITH       | N.A.      |              |           1
addhl     |  ARITH       |           | 1            |           1
addl      |  ARITH       | N.A.      |              |           1
adds      |  ARITH       |           |              |            
aex       |  CORE_CTRL   | N.A.      |              |            
aexl      |  CORE_CTRL   | N.A.      |              |            
and       |  LOGIC       |           |             1|           1
andl      |  LOGIC       | N.A.      |              |           1
asl       |  LOGIC       |           |             1|           1
asll      |  LOGIC       |           |              |            
asls      |  LOGIC       |           |              |            
asr       |  LOGIC       |           |             1|           1
asr16     |  LOGIC       |           |              |            
asr8      |  LOGIC       |           |              |            
asrl      |  LOGIC       |           |              |            
asrs      |  LOGIC       |           |              |            
asrsr     |  LOGIC       |           |              |            
b         |  JUMP        |           | 1           1|           1
bbit0     |  JUMP        |           |              |            
bbit1     |  JUMP        |           |              |            
bclr      |  LOGIC       |           |              |            
bclrl     |  LOGIC       |           |              |            
bi        |  JUMP        |           |              |            
bic       |  LOGIC       |           |              |            
bicl      |  LOGIC       |           |              |            
bih       |  LOGIC       |           |              |            
bl        |  JUMP        |           |              |           1
bmsk      |  LOGIC       |           |              |            
bmskl     |  LOGIC       | N.A.      |              |            
bmskn     |  LOGIC       |           |              |            
bmsknl    |  LOGIC       | N.A.      |              |            
breq      |  JUMP        |           |             0|           0
breql     |  JUMP        | N.A.      |             0|           0
brge      |  JUMP        |           |             0|           0
brgel     |  JUMP        | N.A.      |             0|           0
brhs      |  JUMP        |           |             0|           0
brhsl     |  JUMP        | N.A.      |             0|           0
brk       |  CORE_CTRL   | N.A.      |  N.A.        |           1
brlo      |  JUMP        |           |             0|           0
brlol     |  JUMP        | N.A.      |             0|           0
brlt      |  JUMP        |           |             0|           0
brltl     |  JUMP        | N.A.      |             0|           1
brne      |  JUMP        |           |             0|           0
brnel     |  JUMP        | N.A.      |             0|           0
bset      |  LOGIC       |           |              |            
bsetl     |  LOGIC       |           |              |            
btst      |  COMPARE     |           | 1            |           1
btstl     |  COMPARE     |           |              |            
bxor      |  LOGIC       |           |              |            
bxorl     |  LOGIC       |           |              |            
clri      |  CORE_CTRL   |           |              |            
cmp       |  COMPARE     |           |             0|           1
cmpl      |  COMPARE     |           |              |            
dbnz      |  JUMP        |           |              |            
div       |  ARITH       |           |              |           1
divf      |  ARITH       |           |              |            
divl      |  ARITH       | N.A.      |              |           1
divu      |  ARITH       |           |              |           1
divul     |  ARITH       | N.A.      |              |           1
dmb       |  CORE_CTRL   |           |              |            
dsync     |  CORE_CTRL   |           |              |            
ex        |  CORE_CTRL   |           |              |            
exl       |  CORE_CTRL   |           |              |            
extb      |  MOVE        |           | 1            |           1
exth      |  MOVE        |           | 1            |           1
ffs       |  LOGIC       |           |              |            
ffsl      |  LOGIC       |           |              |            
flag      |  CORE_CTRL   |           |              |            
fls       |  LOGIC       |           |              |            
flsl      |  LOGIC       |           |              |            
j         |  JUMP        |           |             0|           1
jl        |  JUMP        |           |             0|           1
kflag     |  CORE_CTRL   |           |              |            
ld        |  MOVE        |           |              |            
llock     |  ATOMIC      |           |              |            
llockl    |  ATOMIC      |           |              |            
lr        |  CORE_CTRL   | N.A.      |              |           1
lrl       |  CORE_CTRL   |           |              |            
lsl16     |  LOGIC       |           |              |            
lsl8      |  LOGIC       |           |              |            
lsr       |  LOGIC       |           |             1|           1
lsr16     |  LOGIC       |           |              |            
lsr8      |  LOGIC       |           |              |            
lsrl      |  LOGIC       |           |              |            
lstl      |  LOGIC       |           |              |            
max       |  ARITH       |           |              |           1
maxl      |  ARITH       | N.A.      |              |           1
min       |  ARITH       |           |              |           1
minl      |  ARITH       | N.A.      |              |           1
mov       |  MOVE        |           |              |           1
movhl     |  MOVE        |           | 1            |           1
movl      |  MOVE        |           |              |            
mpy       |  ARITH       |           | 1            |           1
mpyl      |  ARITH       | N.A.      |              |           1
mpymul    |  ARITH       | N.A.      |              |           1
mpym      |  ARITH       |           |              |           1
mpyml     |  ARITH       | N.A.      |              |           1
mpymsul   |  ARITH       | N.A.      |              |           1
mpymu     |  ARITH       |           |              |           1
mpyu      |  ARITH       |           |              |           1
mpyuw     |  ARITH       |           |              |           1
mpyw      |  ARITH       |           |              |           1
mpywhfl   |  ARITH       |           |              |            
mpywhflr  |  ARITH       |           |              |            
mpywhfm   |  ARITH       |           |              |            
mpywhfmr  |  ARITH       |           |              |            
mpywhkl   |  ARITH       |           |              |            
mpywhkul  |  ARITH       |           |              |            
mpywhl    |  ARITH       |           |              |            
mpywhul   |  ARITH       |           |              |            
neg       |  ARITH       | N.A.      |              |           1
negs      |  ARITH       |           |              |            
negsh     |  ARITH       |           |              |            
nop       |  CORE_CTRL   |           | 1N.A.        |N.A.        
norm      |  LOGIC       |           |              |            
normh     |  LOGIC       |           |              |            
norml     |  LOGIC       |           |              |            
not       |  LOGIC       |           |              |            
notl      |  LOGIC       |           |              |            
or        |  LOGIC       |           |             1|           1
orl       |  LOGIC       |           | 1            |           1
rcmp      |  COMPARE     |           |              |            
rcmpl     |  COMPARE     |           |              |            
rem       |  ARITH       | N.A.      |              |           1
reml      |  ARITH       | N.A.      |              |           1
remu      |  ARITH       | N.A.      |              |           1
remul     |  ARITH       | N.A.      |              |           1
rlc       |  LOGIC       |           |              |            
rol       |  LOGIC       |           |              |            
rol8      |  LOGIC       |           |              |            
ror       |  LOGIC       | N.A.      |             0|           1
ror8      |  LOGIC       |           |              |            
rrc       |  LOGIC       |           |              |            
rsub      |  ARITH       |           |              |            
rtie      |  CORE_CTRL   |           |              |            
sbc       |  ARITH       |           |              |            
sbcl      |  ARITH       | N.A.      |              |           1
sbcs      |  ARITH       |           |              |            
scond     |  ATOMIC      |           |              |            
scondl    |  ATOMIC      |           |              |            
seteq     |  COMPARE     | N.A.      |             1|           1
seteql    |  COMPARE     | N.A.      |             1|           1
setge     |  COMPARE     | N.A.      |             1|           1
setgel    |  COMPARE     | N.A.      |             1|           1
setgt     |  COMPARE     | N.A.      |             1|           1
setgtl    |  COMPARE     | N.A.      |             1|           1
seths     |  COMPARE     | N.A.      |             1|           1
sethsl    |  COMPARE     | N.A.      |             1|           1
seti      |  CORE_CTRL   |           |              |            
setle     |  COMPARE     | N.A.      |             1|           1
setlel    |  COMPARE     | N.A.      |             1|           1
setlo     |  COMPARE     | N.A.      |             1|           1
setlol    |  COMPARE     | N.A.      |             1|           1
setlt     |  COMPARE     | N.A.      |             1|           1
setltl    |  COMPARE     | N.A.      |             1|           1
setne     |  COMPARE     | N.A.      |             1|           1
setnel    |  COMPARE     | N.A.      |             1|           1
sexb      |  MOVE        |           | 1            |           1
sexbl     |  MOVE        | N.A.      |              |           1
sexh      |  MOVE        |           | 1            |           1
sexhl     |  MOVE        | N.A.      |              |           1
sexwl     |  MOVE        | N.A.      |              |           1
sleep     |  CORE_CTRL   |           |              |            
sqrt      |  ARITH       |           |              |            
sqrtf     |  ARITH       |           |              |            
sr        |  CORE_CTRL   |           |              |           1
srl       |  CORE_CTRL   |           |              |            
st        |  MOVE        |           |              |           1
sub       |  ARITH       |           |             1|           1
sub1      |  ARITH       |           | 1            |           1
sub1l     |  ARITH       | N.A.      |              |           1
sub2      |  ARITH       |           | 1            |           1
sub2l     |  ARITH       | N.A.      |              |           1
sub3      |  ARITH       |           | 1            |           1
sub3l     |  ARITH       | N.A.      |              |           1
subl      |  ARITH       |           |              |           1
subs      |  ARITH       |           |              |            
swap      |  LOGIC       |           |              |            
swape     |  LOGIC       |           |              |            
swapel    |  LOGIC       |           |              |            
swapl     |  LOGIC       |           |              |            
swi       |  CORE_CTRL   |           |              |            
sync      |  CORE_CTRL   |           |              |            
tst       |  COMPARE     |           | 1N.A.        |           1
tstl      |  COMPARE     | N.A.      |  N.A.        |           1
umaxl     |  ARITH       |           |              |            
uminl     |  ARITH       |           |              |            
wevt      |  ATOMIC      |           |              |            
wlfc      |  ATOMIC      |           |              |            
xbfu      |  LOGIC       |           |              |            
xbful     |  LOGIC       |           |              |            
xor       |  LOGIC       |           | 1           1|           1
xorl      |  LOGIC       | N.A.      |             1|           1
