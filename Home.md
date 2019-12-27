Welcome to the Excel-Array-Handling wiki!

***NOTE: this code requires two separate file path changes as it is now. One is in the method getArray() in the Main Java class file, and the other is in the makeExcel() method contained in the ExcelHandling class file. This should be tidied up soon. Example: "C:\\Users\\SOMEONE\\OneDrive\\Documents\\" + excelPath + ".xlsx" should be changed to reflect your own file path. 

*This code must also point to an existing excel file in order to read the data. Don't forget to create one if necessary.

Excel Array Handling was designed to manipulate data from excel spreadsheets. Specifically, it reads the spreadsheet, creates a multidimensional (2D) array to hold the data, and then saves that array to a new spreadsheet. The array was the target of this project, specifically to test code that would eventually allow us to use it to create graphs.

Necessary Libraries:
Java jdk-13.0.1
Javafx sdk-13.0.1
apache-ant-1.10.7
apache poi-4.1.1
Apache poi-4.1.1 ooxml-lib

Additional Jar Files:
poi-4.1.1.jar
poi-ooxml-4.1.1.jar
poi-ooxml-schemas-4.1.1.jar




