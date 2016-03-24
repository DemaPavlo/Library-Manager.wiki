**Lucky me**<br/>

**Situation:** After i came up with idea of my project i had like six day to create it. BUT with my luck, light went of for two day so and third day i was busy. So i had 3 day to implement my idea. <br/>
**Task:** Survive<br/>
**Action:** I did nonstop programming marathon for 3 day without rest and even didn't go to university<br/>
**Result:** Project was completed... almost... But is working<br/>

***

**Image conversion from Image type to byte array and other way (Hardest One)**<br/>

**Situation:** When user clicks edit button and the image of book/member is already present (image is automatically read from database as byte array and converted into Image type that is shown in picture box) then after clicking confirm button strange error appears about image(type Image) conversion back into byte array   <br/>
**Task:** Found out where problem lies<br/>
**Action:** After surfing the internet for 4 hours (yes 4 hours) i didn't found out the problem. Most of advice were that  i didn't close some MemoryStreams or Images but i checked all of it. So i did step by step and found that problem lies in conversion byte array that i read from database to Image type. and after 1 more hour of work i found other way to convert byte using ImageConverter class and thanks god it worked.<br/>
**Result:** Moral exhaustion, but program successfully worked and now member can see their photos :)<br/>

***

**Sending object information**<br/>

**Situation:** When editing book/member/booking i wanted all existing information about this object to fill text boxes so our user wouldn't need to refill everything for no reason.<br/>
**Task:** Data transfer between forms<br/>
**Action:** Add new field in editing form that represent needed data and automatically filled all text boxes<br/>
**Result:** User can now see all information about object he decided to edit<br/>

***

**Lost data in booking process**<br/>

**Situation:** When user confirms booking form two main process a executed. First program finds book that is being booked and changes status to 'not present' and after that creates booking record. But while this was happening error happend and book was shown as 'not present' in library but booking record was NOT created.<br/>
**Task:** Come up with something to prevent data loss<br/>
**Action:** Created transaction to rollback lost data if something will interrupted creating process<br/>
**Result:** Not data lost appeared after that<br/>

***

**Null, bad reference, no data...**<br/>

**Situation:** Hell a lot of problems with null or blank strings or other no fill data<br/>
**Task:** Handle all of possible empty data<br/>
**Action:** A lot of if's, tryParse and other thing to help<br/>
**Result:** Nice data validation<br/>
