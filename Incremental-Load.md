## Project - Incremental Data Loading in Microsoft Fabric 
### **1. Upload Data into Lakehouse file section**  
In this project a folder OrderData is created into files section to add CSV files are used as the source data. Data is loaded into lake house using upload file method. Files are uploaded one by one.

<img width="1802" height="513" alt="image" src="https://github.com/user-attachments/assets/b6934ff1-1e2f-48e7-bbda-96a0935d4d29" />

### **2. Data Processing using Dataflow Gen2 and loading to lakehouse tables section**
1. In lakehouse select get data and choose Dataflow Gen2.
  <img width="381" height="410" alt="image" src="https://github.com/user-attachments/assets/40c4c4f2-7e99-4591-897f-3af5b0c6f5df" />    
                
2. Choose Data Source as lakehouse from onelake catalog option
  <img width="1640" height="815" alt="image" src="https://github.com/user-attachments/assets/e531ffd0-506a-46bf-9793-8acf45b6df40" />

3. Instead of using individual files select the folder OrderData 
 <img width="1642" height="319" alt="image" src="https://github.com/user-attachments/assets/b996882c-a73c-4486-a9eb-4670ba6b512b" />

4. Remove all columns except content
<img width="1513" height="385" alt="image" src="https://github.com/user-attachments/assets/17d6ca56-763d-4c8f-90cc-ef05d5d2dc0e" />

5. Create new column which will changes files to binary files
<img width="1070" height="688" alt="image" src="https://github.com/user-attachments/assets/1c81d2f8-e29e-4cac-b504-fedb4c4ae54a" />

6. Delete content column
<img width="431" height="261" alt="image" src="https://github.com/user-attachments/assets/c52431e9-71f9-4a92-a149-7141aea23872" />

7. Combine files now and click on okay. In the dialogue box you can also select remove files with errors.
<img width="987" height="292" alt="image" src="https://github.com/user-attachments/assets/c91ddf22-5a81-4bdb-bf43-265bb81bb9e4" />

<img width="1462" height="748" alt="image" src="https://github.com/user-attachments/assets/851b4adf-e684-4cf7-9061-9238bf88b5f8" />

8. With this data is saved automatically to lakehouse tables section
<img width="1799" height="292" alt="image" src="https://github.com/user-attachments/assets/07cf44eb-ac6f-4410-b6ef-7f931673b7f4" />






using  activities such Dataflow Gen2 , Stored Procedure and orchestration using Pipelines. 