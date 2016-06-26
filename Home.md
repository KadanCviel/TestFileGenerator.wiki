Welcome to the Test File Generator wiki!

This tool provide a mean to fast create binary file with different size.
The file content contain mix of repeating patern (0x00, 0x01, 0x02,.. ,0xfe,0xff) of 255 bytes 
which appears after index with size of (1,2 or 3) bytes, depend on the files size.
Index         File  
Size          Size
[Bytes]      [Bytes]
1           0< F.S. <128KB
2       128KB< F.S. <48MB
3        48MB< F.S.

This feature is plan to make easy diff between the original file and the file received after test
Test can be sending file from end to end or storing file into storage device (sd-card) and reading it back.
The test purpose is to find if both files are identical or after test file have "holes" or extra data with repeated pattern or if the files add random data or if the original data partly occurred.
 