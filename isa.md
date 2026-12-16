

data / address = 8 bit / 8 bit
register = R0 = 0 (sabit) R1 - R2 - R3 kullanılabilir
komut formatı = 2  byte: [opcode 4][rd 2][rs 2] + [add/imm 8]
mutlak adress
çıkış = 0xFF adresi ekranda görülür

Opcode	Komut	Ne yapar	2. bayt
0000	ALU	rd = rd (funct) rs	funct
0001	ADDI	rd = rd + imm	imm
0010	LOAD	rd = bellek[rs + imm]	imm
0011	STORE	bellek[rs + imm] = rd	imm
0100	BEQ	rd == rs ise PC = adres	adres
0101	BNE	rd ≠ rs ise PC = adres	adres
0110	BLT	rd < rs (işaretli) ise PC = adres	adres
0111	BLTU	rd < rs (işaretsiz) ise PC = adres	adres
1000	JAL	rd = PC + 2, PC = adres	adres
1001	JALR	rd = PC + 2, PC = rs + imm	imm (genelde 0)
1010–1110	(boş)		
1111	HLT	Durdur	kullanılmaz