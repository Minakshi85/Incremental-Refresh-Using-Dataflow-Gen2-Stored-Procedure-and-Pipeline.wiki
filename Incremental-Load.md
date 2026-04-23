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





using  activities such Dataflow Gen2 , Stored Procedure and orchestration using Pipelines. 