---
title: Manual - Contents
layout: default
---

### User's manual and sample files

|                     |                     |                     |          
|:-------------------:|:-------------------:|:-------------------:|
|Basic operation<br>External KataGo setup| [<img src="Manual/Document/GettingStarted-1.0.59.R1CoverPage.png" Width = 300 alt="GettingStarted-1.0.59.R1CoverPage.png"/>](https://wildcard-theboard.github.io/Pan-TheBoard/Manual/Document/GettingStarted-1.0.59.R1.pdf)|Sample file for manual :<br> <a href="https://wildcard-theboard.github.io/Pan-TheBoard/Manual/Document/Getting Started.gbf">Getting Started.gbf</a> <br><br><a href="https://wildcard-theboard.github.io/Pan-TheBoard/Manual/Document/Sample_GBF_1_File.gbf">Sample_GBF_1_File.gbf</a><br>To check out the performance with some <br>exceptional cases such as supr Ko.|
|Go resources and <br>user defined infolist handling  | [<img src="Manual/Document/BuildingCustomeGoResources.R0CoverPage.png" Width = 300 alt="BuildingCustomeGoResources.R0CoverPage.png"/>](https://wildcard-theboard.github.io/Pan-TheBoard/Manual/Document/BuildingCustomeGoResources.R0.pdf)|Sample for Custom Resource.<br> Copy and paste <br>the text into your CustomeResources.dat <br>to build user defined infolist:<br> <a href="https://wildcard-theboard.github.io/Pan-TheBoard/Manual/Document/CustomResources.txt">CustomResources.txt</a>|        

<br><br>

<br><br>
#### * Known issue under review

|                       |                         |
|:----------------------|:------------------------|
| Game tree view <img Width = 200>| Wish MS to improve this issue, but no hope so far. There were some tries of its performance improvement. Wrong symbol could be displayed on game title yet, but it should be OK in use as it does not affect on the information structure. |
| OGS SGF file <img Width = 200>| applied ver 1-0-60. OGS SGF file has breached the rule of branch definition, and it cannot be fixed soon. To make the situation better, the board has added to check and fix the file. Most of the cases, it is working good but could have some exceptional cases.  |
| Kogo's Joseki Dictionary.sgf <img Width = 200>| applied ver 1-0-60. The issue was found when working on the OGS SGF format checker above. The Joseki Dictionary is well known for long time, but seems like it also breaches the branch rule of SGF format. The issue was cross-checked by another letter counting app. For now, I do not know clearly where and how the issue is caused by, and would appreciate if someone let me know the reason. As long as The Board uses the newly revised SGF format checker, Joseki dictionary may not be open properly.     |                  
