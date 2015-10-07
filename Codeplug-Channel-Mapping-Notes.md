	0: (Squelch, Auto Scan, Lone Worker / Analog,Digital)
	1st Digit:
	4 Tight Squelch
	5 Tight Squelch, Auto Scan
	6 Normal Squelch
	7 Normal, Auto Scan
	C Tight Squelch, Lone Worker
	D Tight Squelch, Lone Worker, Auto Scan
	E Normal, Lone Worker
	F Normal, Lone Worker, Auto Scan Checked / BLANK IF FF
	
	2nd Digit:
	1 - Analog 12.5Khz
	2 - Digital 12.5Khz
	3 - BLANK
	9 - Analog 25Khz
	F - BLANK

	1: (Color Code/TS,RX Only,Talk Around)
	1st Digit: 
	0-F = Color Code 0-15
	2nd Digit:
	4 TS1
	5 TS1, Talk Around
	6 TS1, RX Only
	7 TS1, RX Only, Talk Around
	8 TS2
	9 TS2,Talk Around
	A TS2,RX Only
	B TS2,RX Only, Talk Around
	
	2: (Encryption,Private Call,Data Call)
	1st Digit:
	0 No Encryption
	1 Basic Encryption
	2 Enhanced Encryption
	4 None, Private Call Conf Checked
	5 Basic, Private Call Conf Checked
	6 Enhanced, Private Call Conf Checked
	8 None, Data Call Conf Checked
	9 Basic, Data Call Conf Checked
	A Enhanced, Data Call Conf Checked
	C None, Private, Data Call Conf
	D Basic, Private, Data Call Conf
	E Enhanced, Private, Data Call Conf
	
	2nd Digit: 
	0-F = 1-16 Privacy No
	
	3: (RX Ref/Display PTT ID)
	1st Digit:
	E No Display PTT ID
	6 Display PTT ID
	2nd Digit:
	0 - RX Ref Low
	1 - RX Ref Med
	2 - RX Ref High
	8 - RX Ref Low, Emgcy Alarm Ack Checked
	9 - RX Ref Med, Emgcy Alarm Ack Checked
	A - RX Ref High, Emgcy Alarm Ack Checked
	
	4: (Power, TX Ref,VOX,Admit Criteria)
	1st Digit:
	0 Low Power, Always
	1 Low Power, VOX, Always
	2 High Power, Always
	3 High Power, VOX, Always
	4 Low Power, Channel Free
	5 Low Power, VOX, Channel Free
	6 High Power, Channel Free
	7 High Power, VOX, Channel Free
	8 Low Power, CTCSS
	9 Low Power, VOX, CTCSS
	A High Power, CTCSS
	B High Power, VOX, CTCSS
	C Low Power, Color Code
	D Low Power, VOX, Color Code
	E High Power, Color Code
	F High Power, VOX, Color Code
	2nd Digit:
	0 TX Ref Low, No Rev Burst/Turn Off Code, QT 180
	1 TX Ref Med, No Rev Burst/Turn Off Code, QT 180
	2 TX Ref High, No Rev Burst/Turn Off Code, QT 180
	4 TX Ref Low, QT 180
	5 TX Ref Med, QT 180
	6 TX Ref High, QT 180
	8 TX Ref Low, No Rev Burst/Turn Off Code, QT 120
	9 TX Ref Med, No Rev Burst/Turn Off Code, QT 120
	A TX Ref High, No Rev Burst/Turn Off Code, QT 120
	C TX Ref Low, QT 120
	D TX Ref Med, QT 120
	E TX Ref High, QT 120
	
	6: Contact ID (00 = None)
	
	7: Possible Continuation from 6
	
	8: (TOT)
	00-25 : Infinite-(15s-555s TOT)
	
	9: 0-255 in Hex = TOT Rekey Delay(s)
	
	10: Emgcy System ID(00 = None)
	
	11: Scan List ID(00 = None)
	
	12: Group List ID(00 = None)
	
	14: Decode Checkboxes
	1,2,3,4,5,6,7,8
	1,2,4,8,16,32,64,128
	00 = None Checked
	01 = Decode 1 Checked 
	02 = Decode 2 Checked
	04 = Decode 3 Checked
	08 = Decode 4 Checked
	2B(43) = Decode 6, Decode 4, Decode 2, Decode 1 Checked
	
	16-19: RX Freq
	EX: 00 00 37 44 = 443.70000 (400.00000-480.00000)
	
	20-23: TX Freq
	EX: 00 00 37 44 = 443.70000 (400.00000-480.00000)
	
	24-25: CTCSS/DCS Dec (FF FF = None/Digital)
	26-27: CTCSS/DCS Enc (FF FF = None/Digital)
	48 11 = 114.8
	46 85 = D546N (8 = N, C = I)
	62 C6 = D662I
	03 C7 = D703I
	
	28: (RX Signaling 00-04 = None-DTMF4)
	
	29: (TX Signaling 00-04 = None-DTMF4)
	
	32-63: Channel Name
	
	More Data:
	159,15A,15B,15C = Hardware version FF
	165-168 = MCU Version FF for new
	136 = Freq Range (00=136-174,01=350-400,02=400-480,03=450-520)
	2226-222C = Last Program Date (20 15 09 22 11 10 23) = 2015-09-22 11:10:23