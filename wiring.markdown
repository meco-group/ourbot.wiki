# SPI devices

## Components:

### Odroid:

```
Pin Number 	Net Name 	GPIO No 					Pin Number 	Net Name 	GPIO & Export No 
--------------------------------------------------------------------------------------------
1 			5V 										2			GND 		
3 			ADC_0.AIN0 	/							4 			UART_0.RTSN GPA0.2 (#173) 	
5 			UART_0.CTSN GPA0.3 (#174) 	 			6 			UART_0.RXD 	GPA0.0 (#171) 	
7 			SPI_1.MOSI  GPA2.7 (#192) 	 			8 			UART_0.TXD 	GPA0.1 (#172) 	
9 			SPI_1.MISO 	GPA2.6 (#191) 			 	10 			SPI_1.CLK 	GPA2.4 (#189) 	
11 			SPI_1.CSN 	GPA2.5 (#190) 			 	12 			PWRON 		/
13 			XE.INT13 	GPX1.5 (#21) 			 	14 			I2C_1.SCL 	GPB3.3 (#210) 	
15 			XE.INT10 	GPX1.2 (#18) 			 	16 			I2C_1.SDA 	GPB3.2 (#209) 	
17 			XE.INT14 	GPX1.6 (#22) 			 	18 			XE.INT11 	GPX1.3 (#19) 	
19 			XE.INT22 	GPX2.6 (#30) 			 	20 			XE.INT20 	GPX2.4 (#28) 	
21 			XE.INT21 	GPX2.5 (#29) 			 	22 			XE.INT23 	GPX2.7 (#31) 	
23 			ADC_0.AIN3 	/		 	 				24 			XE.INT17 	GPX2.1 (#25) 	
25 			XE.INT15 	GPX1.7 (Soft I2C) 			26 			XE.INT16 	GPX2.0 (#24) 	
27 			XE.INT25 	GPX3.1 (Soft I2C) 	 		28 			GND 		
29 			1.8V		/ 							30 			GND
```

### Level shifter
```
Pin Number  Name		Pin Number  Name      
----------------------------------------
1			GND    		24			GREF
2			SREF    	23			DREF
3			S1    		22			D1
4			S2    		21			D2
5			S3    		20			D3
6			S4    		19			D4
7			S5    		18			D5
8			S6    		17			D6
9			S7    		16			D7
10			S8    		15			D8
11			S9    		14			D9
12			S10    		13			D10
```
### IMU
```
VIN
3.3V
GND
SCL
SDA
CSG
CSXM
SDOG
SDOXM
```
## Connections

### Odroid
```
From		Pin Number 	Net Name 	GPIO No		To			From	Pin Number 	Net Name 	GPIO & Export No 	To
------------------------------------------------------------------------------------------------------------------
			1 			5V 						VIN(IMU)			2			GND 		
			3 			 			/								4 						173 	
			5 			 			174 	 						6 						171 	
			7 			SPI_1.MOSI  192 	 	S8(level)			8 						172 	
			9 			SPI_1.MISO 	191 		S9(level)			10 			SPI_1.CLK 	189 		S10(level)
			11 			SPI_1.CSN 	190 							12 						/
			13 						21 			S3(level)			14 						210 	
			15 						18 			S4(level)			16 						209 	
			17 						22 			 					18 						19 	
			19 						30 			 					20 						28 	
			21 						29 			 					22 						31 	
			23 						/		 	 					24 						25 	
			25 						Soft I2C 						26 						24 	
			27 						Soft I2C 	 					28 			GND 		
			29 			1.8V		/ 			SREF(level)			30 			GND						GND(level), GND(IMU) 
```

### Level shifter
```
From			Pin Number  Name	To		From					Pin Number  Name    To
------------------------------------------------------------------------------------------------
GND(odroid)		1			GND    			3.3V(IMU)				24			GREF		
1.8V(odroid)	2			SREF    		3.3V(IMU)				23			DREF
				3			S1    									22			D1
				4			S2    									21			D2
Pin 13(odroid)	5			S3    									20			D3		CSG(IMU)
Pin 15(odroid)	6			S4    									19			D4		CSXM(IMU)
				7			S5    									18			D5
				8			S6    									17			D6
				9			S7    									16			D7
MOSI(odroid)	10			S8    									15			D8		SDA(IMU)
MISO(odroid)	11			S9    			SDOXM(IMU), SDOG(IMU)	14			D9		
CLK(odroid) 	12			S10    									13			D10		SCL(IMU)
```
GREF and DREF come from 3.3V IMU, but with 200 kOhm resistor in between. So there is one way from the GREF/DREF to the 3.3V, i.e. via the 200 kOhm resistor.

### IMU
```
From							To
----------------------------------
5V(odroid)		VIN
				3.3V			3.3V(split see below)
GND(odroid)		GND
D10(level)		SCL
D8(level)		SDA
D3(level)		CSG
D4(level)		CSXM
D9(level)		SDOG
D9(level)		SDOXM
```
Between level outputs and IMU inputs there are pull-up resistors. Values: 380 Ohm for CSG and CSXM, 1.8 kOhm for SCL, SDA and SDOG/SDOXM

Wiring:
```
level output --> resistor --> 3.3V
             --> IMU input
```

So there are two ways from the level output: immediately to the IMU input, or to the 3.3V via the pull-up resistor