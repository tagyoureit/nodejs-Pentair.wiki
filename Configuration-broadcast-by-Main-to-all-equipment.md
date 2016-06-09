**This page needs to be cleaned up**

It always seemed that there should be a way for the Main controller to tell the remote controls/wireless/etc what the pool configuration is.  Sure enough, if any material changes (change temperature, circuit names, circuit configuration, schedules, egg timers, etc the controller will re-broadcast the setup to all devices.  The setup seems rather confusing, but with some collaboration (and testing), we should be able to decode it.

Here is what I know so far:

# Initial Request
`
From remote:		16	34	197	1	0	1	167																															
Main responds:		15	16	5	8	19	45	4	31	5	16	0	1	1	84																								
				Cmd	Len																																		
`																																							

## Next Request	
																																						
`	                16	34	216	1	1	1	187`
																															
`Main Response:		15	16	24	31	1	128	0	2	0	1	6	2	12	4	9	11	7	6	8	128	8	132	3	15	5	3	214	128	46	108	2	152	232	220	232	8	38	`
		
																																							
##Next Request
		16	34	216	1	2	1	188																															
		15	16	24	31	2	128	3	2	0	12	3	5	5	13	7	14	11	0	3	0	3	0	3	0	3	12	232	220	208	184	232	232	232	232	28	8	242	
				Cmd	Len																																		
																																							
		16	34	253	1	0	1	223																															
		15	16	252	17	0	2	90	0	0	1	10	0	0	0	0	0	0	0	0	0	0	2	66															
																																							
		16	34	222	1	0	1	192																															
		15	16	30	16	0	0	0	0	1	72	0	0	0	46	0	0	0	2	0	0	1	117																
																																							
		16	34	221	1	0	1	191																															
		15	16	29	24	2	0	0	0	128	1	255	255	255	0	7	2	1	8	5	6	7	8	9	10	1	2	3	4	4	204								
																																							
		16	34	224	1	0	1	194																															
		15	16	32	11	0	7	2	1	8	5	6	7	8	9	10	1	56																					
																																							
		16	34	224	1	1	1	195																															
                165	10	15	16	2	29	19	45	0	0	0	0	252	213	21	0	7	0	0	128	214	0	13	4	85													
																																							
		16	34	224	1	1	1	195																															
		15	16	32	11	1	1	2	3	4	5	6	7	8	9	10	1	49																					
																																							
		16	34	214	1	0	1	184																															
		15	16	22	16	0	2	0	0	0	1	50	10	1	144	13	122	15	130	0	0	2	220																
																																							
		16	34	226	1	0	1	196																															
		15	16	34	3	7	128	0	1	122																													
																																							
		16	34	225	1	0	1	195																															
		15	16	33	4	1	2	3	4	0	253																												
																																							
		16	34	227	1	0	1	197																															
		15	16	35	2	16	0	1	3																														
																																							
		16	34	232	1	0	1	202																															
		15	16	40	10	0	0	0	254	1	0	0	0	0	0	1	255																						
	
##Custom Names 1-10
These are the custom names that can be configured from the screenlogic interface.  Bits 6+ are the Ascii characters.																																						

`		16	34	202	1	0	1	172																															
`Custom Name 1	15	16	10	12	0	87	116	114	70	97	108	108	32	49	0	251	4	236																				
                        					W	t	r	F	a	l	l	 	1																																																										
`		16	34	197	1	0	1	167
`		15	16	5	8	19	45	4	31	5	16	0	1	1	84																																																														
`		16	34	202	1	1	1	173
`		15	16	10	12	1	87	116	114	70	97	108	108	32	49	46	53	4	85																				
Custom Name 2				Cmd	Len	Label?	W	t	r	F	a	l	l	 	1	.	5																																					
		16	34	202	1	2	1	174																															
Custom Name 3		15	16	10	12	2	87	116	114	70	97	108	108	32	50	0	251	4	239
							W	t	r	F	a	l	l	 	2																								
                        16	34	202	1	3	1	175																															
Custom Name 4		15	16	10	12	3	87	116	114	70	97	108	108	32	51	0	251	4	241																				
							W	t	r	F	a	l	l	 	3																																																															
		16	34	202	1	4	1	176																															
Custom Name 5		15	16	10	12	4	80	111	111	108	32	76	111	119	0	228	251	5	179
							P	o	o	l		L	o	w																																																																
		16	34	202	1	5	1	177																															
Custom Name 6		15	16	10	12	5	85	83	69	82	78	65	77	69	45	48	54	3	220
			U	S	E	R	N	A	M	E	-	0	6																																						
		16	34	202	1	6	1	178																															
Custom Name 7		15	16	10	12	6	85	83	69	82	78	65	77	69	45	48	55	3	222
							U	S	E	R	N	A	M	E	-	0	7																																						
	16	34	202	1	7	1	179
Custom Name 8		15	16	10	12	7	85	83	69	82	78	65	77	69	45	48	56	3	224
			U	S	E	R	N	A	M	E	-	0	8
	16	34	202	1	8	1	180																															
Custom Name 9		15	16	10	12	8	85	83	69	82	78	65	77	69	45	48	57	3	226																				
							U	S	E	R	N	A	M	E	-	0	9																																					
		16	34	202	1	9	1	181																															
Custom Name 10		15	16	10	12	9	85	83	69	82	78	65	77	69	45	49	48	3	219																				
							U	S	E	R	N	A	M	E	-	1	0

##I think this section is for circuit name/function/section, but not 100% sure.  I can see the 7th bit in the broadcast changes, and I think this corresponds to the circuit name, but I don't have a list of all the names and their corresponding values (they are displayed alphabetically including the custom names in the remote).																																							
		16	34	203	1	1	1	174																															
		15	16	11	5	1	1	72	0	0	1	40																																																																
		16	34	203	1	2	1	175																															
		15	16	11	5	2	0	46	0	0	1	14																											
																																							
		16	34	203	1	3	1	176																															
		15	16	11	5	3	0	2	0	0	0	227																											
																																							
		16	34	203	1	4	1	177																															
		15	16	11	5	4	5	22	0	0	0	253																											
																																							
		16	34	203	1	5	1	178																															
		15	16	11	5	5	64	201	0	0	1	236																											
																																							
		16	34	203	1	6	1	179																															
		15	16	11	5	6	66	61	0	0	1	99																											
																																							
		16	34	203	1	7	1	180																															
		15	16	11	5	7	7	74	0	0	1	54																											
																																							
		16	34	203	1	8	1	181																															
		15	16	11	5	8	7	63	0	0	1	44																											
																																							
		16	34	203	1	9	1	182																															
																																							
		15	16	11	5	9	7	55	0	0	1	37																											
		16	34	203	1	10	1	183																															
		15	16	11	5	10	0	0	0	0	0	232																											
		16	34	203	1	11	1	184																															
		15	16	11	5	11	14	79	0	0	1	70																											
		16	34	203	1	12	1	185																															
		15	16	11	5	12	0	200	0	0	1	178																											
		16	34	203	1	13	1	186																															
		15	16	11	5	13	0	202	0	0	1	181																											
		16	34	203	1	14	1	187																															
		15	16	11	5	14	0	203	0	0	1	183																											
		16	34	203	1	15	1	188																															
		15	16	11	5	15	0	64	0	0	1	45																											
		16	34	203	1	16	1	189																															
		15	16	11	5	16	14	53	0	0	1	49																											
		16	34	203	1	17	1	190																															
		15	16	11	5	17	14	53	0	0	1	50																											
		16	34	203	1	18	1	191																															
		15	16	11	5	18	14	53	0	0	1	51																											
		16	34	203	1	19	1	192																															
		15	16	11	5	19	0	0	0	0	0	241																											
		16	34	203	1	20	1	193																															
		15	16	11	5	20	0	93	0	0	1	79																											
								Start		End																													
##SCHEDULES
The section starts the schedules.  6th bit seems to be the schedule #. The time is in HH MM (start) followed by HH MM (end) again in the 7th bit (through 10th bit).  If the first HH is 25, then it is not a schedule, but an Egg timer.  The 11th bit determines the days of the week, I just haven't had time to decode it yet.


`

   Sched#   CIRCUIT   HH   MM   HH   MM     Days   
Request Sched?
      16   34   209   1   1   1   180   

POOL SCHEDULE   9:29->15:55   Every Day
      15   16   17   7   1   6   9   29   15   55   255   2   88   
      16   34   209   1   2   1   181   

CLEANER SCHEDULE   14:00-15:30     TU, TH, FR, SU  
      15   16   17   7   2   4   14   0   15   30   181   1   220      

      16   34   209   1   3   1   182   

SPA EGG TIME      
      15   16   17   7   3   1   25   0   4   0   0   1   7   

      16   34   209   1   4   1   183   
Pool Egg Timer      
      15   16   17   7   4   6   25   0   6   30   0   1   45   

      16   34   209   1   5   1   184   
CLEANER EGG TIMER      
      15   16   17   7   5   4   25   0   4   0   0   1   12   

      16   34   209   1   6   1   185   
POOL LOW SCHED   21:10->23:55   
      15   16   17   7   6   15   21   10   23   55   255   2   103  126

      16   34   209   1   7   1   186   
POOL LOW SCHED      1:01->9:20AM     
      15   16   17   7   7   15   1   1   9   20   255   2   26   
   
      16   34   209   1   8   1   187   
SPA LIGHT EGG TIMER      15   16   17   7   8   7   25   0   2   0   0   1   16   

      16   34   209   1   9   1   188   
Empty?      
      15   16   17   7   9   0   0   0   0   0   0   0   239   

      16   34   209   1   10   1   189   
Path Lights Egg Timer      
      15   16   17   7   10   9   25   0   4   15   0   1   37   

      16   34   209   1   11   1   190   

SPILLWAY SCHEDULE      
      15   16   17   7   11   11   13   0   13   10   255   2   31   
      16   34   209   1   12   1   191   EVERY DAY!?   


Spa??  But why circuit 5? 13:30->13:40   
      15   16   17   7   12   5   13   30   13   40   145   1   232   
      16   34   200   1   0   1   170   TH, SU   


Schedule?      15   16   8   13   86   86   84   86   100   7   0   0   87   0   0   0   0   2   251     
    Len   Last Pool Temp   Set Point   ??   Last Spa Temp   Spa Set Pt   Heater Mode??     degrees??   

`  

##Last section of config... Unknown so far
      16   34   231   1   0   1   201   
      15   16   39   32   7   0   0   0   8   0   0   0   9   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   1   45
      15   16   5   8   19   46   4   31   5   16   0   1   1   85     
`