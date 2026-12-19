## December  18  -   4.5 hour
### MADE THE SCHEMATICS 

So I started with making the USB-C receptor circuit first 
<br><img width="458" height="426" alt="Screenshot 2026-12-19 005601" src="https://github.com/user-attachments/assets/95a5b3e9-082d-49c1-a3fd-2d1fd1c7e887" />
<br>
after that I made the 3.3 V regulator circuit . for that I used AP63203WU and I added reverse polarity protection and Pi Filter  and this is how it looks
<br><img width="1040" height="211" alt="Screenshot 2026-12-19 005614" src="https://github.com/user-attachments/assets/61f12ce7-725d-4487-822e-20ed15fa0c59" />
<br>

then I added the circuit for the Boot and EN pins 
<br> <img width="488" height="347" alt="Screenshot 2026-12-19 005633" src="https://github.com/user-attachments/assets/9f7244f7-445e-44ca-a4c0-6a8e1f06456f" />
<br>

then I added all the important connections labels onto the ESP32-S3-WROOM-1 connector after that i added 2 15 pin connector and labeling them were the hardest part as I had to make sure that the routs ends up being clean and this is how it looks 
<br><img width="785" height="423" alt="Screenshot 2026-12-19 010507" src="https://github.com/user-attachments/assets/3081a439-76e9-424b-9883-097c1c22d574" />
<br>

## December  19  -   2.75 hour
### Did the PCB Layout 
So I started up with the PCB layout and this is how it looked 
<br> <img width="392" height="542" alt="Screenshot 2026-12-19 155902" src="https://github.com/user-attachments/assets/95a06784-4398-468a-b6e1-2e7b9583be0d" />
<br>
then I started organizing components to it's circuit . First I made the USB-C circuit <br> <img width="343" height="332" alt="Screenshot 2026-12-19 160044" src="https://github.com/user-attachments/assets/d2b8e961-f001-412f-b6d5-dde678ed3600" />
<br>
then I moved to make the Voltage regulator circuit <br> <img width="875" height="552" alt="Screenshot 2026-12-19 160331" src="https://github.com/user-attachments/assets/252ae244-0644-4195-8dc6-69f08a01eb4a" />
<br> this is how it looks at the end <br> <img width="837" height="422" alt="Screenshot 2026-12-19 160643" src="https://github.com/user-attachments/assets/3d239748-748d-4576-aba7-79b0fd7578d5" />
<br>
at the the the switch circuit <br><img width="737" height="258" alt="Screenshot 2026-12-19 160850" src="https://github.com/user-attachments/assets/09738e65-f63f-47e6-baa8-69b84730b8c5" />
<br>
Now this is how the PCB looks now .<br><img width="497" height="633" alt="Screenshot 2026-12-19 160856" src="https://github.com/user-attachments/assets/af71383e-ffb3-4d6a-a6bb-fec20e98f76a" />
<br> Now I started placing everything the the order first I placed the ESP32 and the connectors pin with the USB-c and the resistor <br><img width="718" height="758" alt="Screenshot 2026-12-19 161045" src="https://github.com/user-attachments/assets/65a2ed30-6b69-47cf-a219-2a42f61d41fc" />
<br>
after that I placed and organized the voltage regulator and the switch circuit <br><img width="527" height="622" alt="Screenshot 2026-12-19 161422" src="https://github.com/user-attachments/assets/e38b4fc7-d351-46b6-b3a1-f51e6d75ff16" />
<br>
then I added all the decoupling capacitors and this is how it looks finally <br><img width="752" height="772" alt="Screenshot 2026-12-19 161558" src="https://github.com/user-attachments/assets/ac3b9d86-02b6-4cff-81d4-206e1a46ed29" />
<br>

## December  19  -   1.25 hour
### Finalizing the PCB Layout

So First I added the boundary and curved it edges then I started adding text Infront of each connector pin specifying which connection it is connected to <br> <img width="335" height="577" alt="Screenshot 2026-12-19 161949" src="https://github.com/user-attachments/assets/b207ef98-ad6f-4900-b891-fc82d9f27cc2" />
<br> then after all that I added a text LOGO in the back side and this is the final look <br><img width="532" height="552" alt="Screenshot 2026-12-19 162859" src="https://github.com/user-attachments/assets/7a44a5a2-d355-4e77-ad5d-446c013b20e7" />
<br><img width="670" height="720" alt="Screenshot 2026-12-19 162809" src="https://github.com/user-attachments/assets/7a175206-3dc1-44cc-8db3-789145235683" />
<br><img width="631" height="666" alt="Screenshot 2026-12-19 162751" src="https://github.com/user-attachments/assets/f9bc7f8f-221c-472f-b264-5e68ffc54397" />
<br>



## December  19-20  -   3.25 hour
### Routing the PCB 

So first I routed the differential pair <br> <img width="1082" height="728" alt="Screenshot 2026-12-19 234916" src="https://github.com/user-attachments/assets/3c6e8a87-1e27-4a9b-9daa-d57087e5bbb6" />
<br> then I routed the voltage regulator circuit <br> <img width="963" height="770" alt="Screenshot 2026-12-19 235135" src="https://github.com/user-attachments/assets/ac17ad6e-5042-4111-865a-5593a7dcee4f" />
<br> after that I routed all the other components <br> <img width="1113" height="781" alt="Screenshot 2026-12-19 235422" src="https://github.com/user-attachments/assets/8ced4c67-5772-4f60-b4ce-dd8fbfa2762e" />
<br> then I started routing to the Connectors . First I routed the right connector I made sure that the routs are clean and easy for fillzone and have space for other routs as well <br> <img width="772" height="565" alt="Screenshot 2026-12-19 235655" src="https://github.com/user-attachments/assets/0beadede-5dd0-4471-8be2-22b071cddeac" />
<br> <img width="780" height="776" alt="Screenshot 2026-12-20 000403" src="https://github.com/user-attachments/assets/eade65fd-b999-4368-b6eb-9bfc8e107625" />
<br> 
then I started routing the left side. While routing I has to make multiple changes onto the pre existing routs and other <br> <img width="375" height="750" alt="Screenshot 2026-12-20 000750" src="https://github.com/user-attachments/assets/1b02552a-dc50-414b-8f6a-0861dd128268" />
<br> <img width="582" height="653" alt="Screenshot 2026-12-20 001136" src="https://github.com/user-attachments/assets/4c991129-0b55-44bf-847c-b590b1605f6d" />
<br> at the end I added the fillzone <br> <img width="913" height="715" alt="Screenshot 2026-12-20 001247" src="https://github.com/user-attachments/assets/84fecb19-bb8c-4efe-9991-648f80a9a686" />
<br>  <img width="632" height="650" alt="Screenshot 2026-12-20 001347" src="https://github.com/user-attachments/assets/b6f93bb0-4396-42d2-8781-3335b5696c7b" />
<br> 


## December  20  -   1.75 hour
###  Solving all the disconnections and DRC the board 
So I had a look onto the board and it had a lot of disconnections <br><img width="462" height="673" alt="Screenshot 2026-12-20 002511" src="https://github.com/user-attachments/assets/bbfd9de8-d56f-43d2-b006-74d894d45693" />
 <br> <img width="1340" height="438" alt="Screenshot 2026-12-20 002627" src="https://github.com/user-attachments/assets/ef124cf7-075b-4c18-b360-ee073b60810c" />
<br> So I started solving them one by one <br> <img width="651" height="607" alt="Screenshot 2026-12-20 002927" src="https://github.com/user-attachments/assets/a0ab2b56-c8cf-4f2c-9475-46810e5c1061" />
 <br> more errors So I staring solving them as well <br><img width="757" height="492" alt="Screenshot 2026-12-20 002949" src="https://github.com/user-attachments/assets/298bb0d2-13af-4006-83f7-203832ad771e" />
<br><img width="460" height="348" alt="Screenshot 2026-12-20 003151" src="https://github.com/user-attachments/assets/5bb3fb07-b2e2-472b-92de-d48c34010c1b" />
 <br>
after solving all the errors I DRC the board and found more errors . SO I solved them and this is how it looks NOW <br> <img width="846" height="706" alt="Screenshot 2026-12-20 003835" src="https://github.com/user-attachments/assets/f5928aba-be96-4890-86c0-975d284883d4" />
<br> <img width="722" height="701" alt="Screenshot 2026-12-20 003914" src="https://github.com/user-attachments/assets/2f1c22e8-4cb0-42a5-ab73-7964a73abc47" />
<br>

## December  20  -   1.0 hour
###  added everthing to  github and BOM/README

So I organized ever important file related to the project and pushed it onto github then I made the BOM.csv and then made the proper readme 


<br><img width="1798" height="911" alt="Screenshot 2026-12-20 013239" src="https://github.com/user-attachments/assets/8218f1f8-d54e-46ee-af07-5a81f1ec64a5" />
<br>

### MADE THE SCHEMATICS  -   4.5 hour
### Did the PCB Layout   -   2.75 hour
### Finalizing the PCB Layout -   1.25 hour
### Routing the PCB  -   3.25 hour
###  Solving all the disconnections and DRC the board -   1.75 hour
###  added everthing to  github and BOM/README -   1.0 hour
### Total - 14.5 hour

