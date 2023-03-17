**Welcome to the nomiden wiki!**

This wiki explains how the functions in this package work and guides on how to contribute to this package.

### About the package
`nomiden` is a package that extracts informations from Indonesian ID numbers. Currently `nomiden` is only limited to extracting info from NIK (Nomor Induk Kependudukan) and KK (Kartu Keluarga). The functions in this package work by these fundamental concepts:
* NIK or KK consists of 16 digits
* Each two digits represent an information
  * Digit 1-2: Province
  * Digit 3-4: City
  * Digit 5-6: District
  * Digit 7-8: Gender and birth/registration date (1-31)
  * Digit 9-10: Birth/registration month (1-12)
  * Digit 11-12: Birth/registration year
  * Digit 13-16: Registration code (computer-generated)