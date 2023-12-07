# 1 Need statements
A company named “YZ”, is in need of automatic cleaner for the factory floor
## 1.1 Question And Answer
|Sl.No|Question|Answer|Objective|Constraints|Functions|
|-----|--------|------|---------|-----------|---------|
1 |   Once the machine   arrives,how quickly can we use it ? | Within 10 seconds we   can use it |   |Yes|   
2 | Weather the machine   is automatic or semi-automatic | Automatic | Yes |   |  
3 | What should be the   price of the machine ? | 3000 Rs|   |  Yes | 
4 | What should be the   shape of the machine? | quadrilateral | Yes |   |  
5 | Which battery is used   in the machine? | Lithium-Ion | Yes |   |  
6 | What should be the   battery capacity of the machine? | 12V |   |  Yes |
7 | How machine will indicate about its completion of work ?|Through Alert alarming| | |Yes
8 |Can they clean floors even when we are not at home?|They can be programmed to operate on schedule| | |Yes
9|How we can control machine ?|Through mobile apps or remote control| | |Yes|
10|How it will detect durt and debris?|Through ultrasonic sensors| | |Yes|
### 1.2 Basic Survey and Requirement
|sl.No|Observation from Survey|Requirements|
|-----|-----------------------|------------|
1 | weight of the machine | It should be easy to carry and   transportable |   |  
2 | No. of operations | Machine should be work for atleast 5 to 6 hours |   |  
3 | Cost | Machine should be built with minium budget |   |  
4 | Materials to be used | Materials used to build , must be   non toxic and light weight  and   easily available
5 | No. of scrubber used | 2 to 3 scrubber should be used per machine |   | 
### 1.3 Identifying client`s Objectives
|si no.|objectives|
|------|----------|
|1| Machine should be  automatic|
|2|Machine should have the shape of quadrilateral |
|3|DC motor should be used in the machine| 
### Problem definition version  1.1
Design a automatic floor cleaning machine. The shape of the machine should be quadrilateral , in order to clean every corner. DC motor be used in machine.
### 1.4 Identify Constraints
|SI NO.|Constraints|
|------|-----------|
|1|Machine should have the capacity to clean per floor within 3 minutes|
|2|Price of the machine is to be around 3000|
|3|The battery capacity of machine should be of 12 V|
### Problem definition version 1.2
Design a automatic floor cleaning machine. The shape of the machine should be quadrilateral, in order to clean every corner.  DC motor be used in machine.Machine should have the capacity to clean per floor within 3 minutes . Price of the machine is to be around 3,000. The battery capacity of machine should be 12 V.
### 1.5 Establish Functions
|SI No.|Functions|
|------|---------|
|1|Machine should indicate about its completion of work through alerting an alarming|
|2|They will clean floors even when we are not at home through by operating the schedule|| 
|3|It should detect durt and debris while cleaning|
|4|It should have the capacity of automatic charging|
|5|We can control machine through remotes and smartphone apps| 
### Problem definition version 1.3
Design a automatic floor cleaning machine. The shape of the machine should be quadrilateral , in order to clean every corner.  DC motor should be used in machine..Machine should have the capacity to clean per floor within 3 minutes . Price of the machine is to be around 3,000. The battery capacity of machine should be 12V. Machine should indicate about its completion of work through alerting an alarming. They will clean floors even when we are not at home through by operating the schedule.It should detect durt and debris while cleaning.It should have the capacity of automatic charging.We can control machine through remotes and smartphone apps
# 2 Conceptual Design and Product Architecture
## 2.1 Establishing Functions
### Table 1 : List of identified functions 
|SI NO.|Functions from users perspective|Functions from designer perspective|
|------|--------------------------------|-----------------------------------|
1 | Efficient Cleaning | Cleaning Mechanism
2 | Time-Saving | Navigation and Mapping
3 | Convenience | Navigation and Mapping
4 | Customizable Cleaning Modes: | User Interface
5 | Programmable Cleaning Schedule | Customizable Cleaning Modes
6 | Remote Control and Smartphone Apps | Scheduled Cleaning
7 | Automated Charging | Automatic Charging and Docking
8 | Dirt and Debris Detection | Obstacle Detection and Avoidance
9 | Noise Reduction | Noise Reduction
10 | Maintenance Alerts | Dirt and Debris Detection
11 | Compatibility with Smart Home Systems: | Maintenance Alerts
12 | Improved Air Quality | Durability and Robustness
13 | Mapping and Navigation | Durability and Robustness
14 | Pet-Friendly | Compact and Sleek Design
15 | Energy Efficiency | Cost-Effective Manufacturing
## 2.2 Morphological chart
### 2.3 Function tree
![Screenshot (10)](https://github.com/B-DIV-2023-2024-ODD/B6/assets/145670219/afc8a18a-0c0b-4c5a-af82-e98813532287)
### 2.4 Function clustering
![Screenshot (11)](https://github.com/B-DIV-2023-2024-ODD/B6/assets/145670219/a980cbd1-355d-4f80-b03f-8b6986280f91)
### 2.5 Sub system identified
1. Cleaning unit
2. Sensing unit
### 2.5 Establishing means : Morphological chart
![Screenshot (12)](https://github.com/B-DIV-2023-2024-ODD/B6/assets/145670219/82fc82a9-72e5-4687-905c-903beb070748)
###  2.6 Concept Generation
## 2.61 Concept 1
![WhatsApp Image 2023-10-20 at 20 27 34_81b82c70](https://github.com/B-DIV-2023-2024-ODD/B6/assets/145670219/b7e4e517-88de-4d42-94e4-4eeae505ac7f)
f847c5adb)
## 2.62 Concept 2
![WhatsApp Image 2023-10-20 at 20 27 35_89c270db](https://github.com/B-DIV-2023-2024-ODD/B6/assets/145670219/6789c7a2-dfbc-4cc2-9fb4-da0b18f197d0)
## 2.63 Concept 3
![WhatsApp Image 2023-10-19 at 13 15 07_c15fcb63](https://github.com/B-DIV-2023-2024-ODD/B6/assets/145670219/29c008ce-1cd3-4a2c-8b83-6befae0a756e)
## Pugh chart
|Design objective|weight|Design 1|Design 2|Design 3|Design 4|
|----------|------|-----|-----|----|---|
|Safety|9|-|Datum|-|+|
|Ease of use|3|+|Datum|-|+|
|Probability|5|+|Datum|+|-|
|Use of standard parts|8|0|Datum|-|++|
|Cost|7|+|Datum|+|-|
|Score(+)||15||12|28|
|Score(-)||9||20|12|
|Total||6||-8|16|
## Justification of the scores given
|Design no.|Objectives|Score allocated|Justification|
|-----|-----|----|----|
|1|Power cosumption|6|High power consumption|
||Ease of use|8|It can be easily used|
||portability|8|It is portable|
||Maintenance|9|High maintenance|
||Cost|5|Expensive|
|2|Power cosumption|7|Low power consumption|
||Ease of use|4|It cannot be easily used|
||portability|5|it is not much portable|
||Maintenance|8|High maintenence|
||Cost|8|Low cost|
|3|Power cosumption|8|Low power consumption|
||Ease of use|4|It cannot be easily used|
||portability|5|it is not much portable|
||Maintenance|6|Low maintenence|
||Cost|6|Affordable cost|
|4|Power cosumption||Datum|
||Ease of use||Datum|
||portability||Datum|
||Maintenance||Datum|
||Cost||Datum|


















|Low cost|
























