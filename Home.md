Welcome to the Test File Generator wiki!

This tool provide a mean to fast create binary file with different size.
The file content contain mix of repeating pattern (0x00, 0x01, 0x02,.. ,0xfe,0xff) of 255 bytes 
which appears after index with size of (1,2 or 3) bytes, depend on the files size.                       
(Index Size = 1[Bytes] when File Size less then 128[KBytes])                                        
(Index Size = 2[Bytes] when File Size less then 48[MBytes])                                          
(Index Size = 3[Bytes] when File Size more then 48[MBytes])                                        
This tool purpose is to make diff easy diff between the original file and the file after some test.
Test Examples:
1) send file from Originator Side to Terminator Side, compare the Originator file and the Terminator file. If both files are identical the test pass. 
2) Store the Original file into storage device (e.g. sd-card) and reading it back, compare the Original file to the read file. If both files are identical the test pass.

If the files (before the test and after the test) are not identical, the file special content will make it easy to
analyze the problem. For example if data is missing ("holes") in the file after test, the "holes" can appears at random possessions or with repeated offset pattern which can help to detect the origin of the problem. 
If random data is added or original data replace by other (Random or not random data) it can help us to detect the problem origin.

For Run time environment download ‎Microsoft .NET Framework 4 from: 
https://www.microsoft.com/he-il/download/details.aspx?id=40779