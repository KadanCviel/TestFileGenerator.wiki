Welcome to the Test File Generator wiki!

This tool provide a mean to fast create binary file with different size.
The file content contain mix of repeating pattern (0x00, 0x01, 0x02,.. ,0xfe,0xff) of 255 bytes 
which appears after index with size of (1,2 or 3) bytes, depend on the files size.                       
(Index Size = 1[Bytes] when File Size less then 128[KBytes])                                        
(Index Size = 2[Bytes] when File Size less then 48[MBytes])                                          
(Index Size = 3[Bytes] when File Size more then 48[MBytes])                                        
This feature is plan to make easy diff between the original file and the file received after test
Test can be sending file from end to end or storing file into storage device (sd-card) and reading it back.
The test purpose is to find if both files are identical or after test file have "holes" or extra data with repeated pattern or if the files add random data or if the original data partly occurred.

For Run time environment download ‎Microsoft .NET Framework 4 from: 
https://www.microsoft.com/he-il/download/details.aspx?id=40779