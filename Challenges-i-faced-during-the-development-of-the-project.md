1. Image conversion from Image type to byte array and other way (Hardest One)

Situation: When user clicks edit button and the image of book/member is already present (image is automatically read from database as byte array and converted into Image type that is shown in picture box) then after clicking confirm button strange error appears about image(type Image) conversion back into byte array   
Task: Found out where problem lies
Action: After surfing the internet for 4 hours (yes 4 hours) i didn't found out the problem. Most of advice were that  i didn't close some MemoryStreams or Images but i checked all of it. So i did step by step and found that problem lies in conversion byte array that i read from database to Image type. and after 1 more hour of work i found other way to convert byte using ImageConverter class and thanks god it worked.
Result: Moral exhaustion, but program successfully worked and now member can see their photos :)

***

2. Sending object information

Situation: When editing book/member/booking i wanted all existing information about this object to fill text boxes so our user wouldn't need to refill everything for no reason.
Task: Data transfer between forms
Action: Add new field in editing form that represent needed data and automatically filled all text boxes
Result: User can now see all information about object he decided to edit

***
