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

The functions for NIK and KK are contained in separate modules: `nik.py` and `kk.py`. The functions are then implemented in an object-oriented way as attributes (and methods, if you would like to make one in the future) in `reader.py`.

Unit tests are written in files under the `tests/` folder, with each test file addressed for each module.

Documentation was made with `readthedocs`. Its API reads docstrings, so future documentations can be written as docstrings inside the modules, and the documentation site will update automatically at each Github push origin.

### How to Contribute
Here are some ideas to help you start contributing to this project and developing this package.
* Clear up typos in README, documentations, and guides (including this wiki!)
* Raise/handle errors when NIK birth month or KK registration month > 12
* Raise/handle errors when KK registration date > 31
* Raise/handle errors when region code does not match any of the code in the data
* Make new functions inside `nik.py` or `kk.py`
* Make new modules to read other kinds of ID number, e.g. SIM (Surat Izin Mengemudi) or NPWP (Nomor Pokok Wajib Pajak)
* Make attributes or methods from the new functions
* Make unit tests for the new functions, or make better unit tests for existing functions
* Add and complement existing docstrings and comments to enhance code readability for future developers
* Make docstrings and examples for the new functions

To get your hands on this project, please open an issue so we can discuss the issue first before you can send in a pull request. This project is open for contribution from everyone, but since it is a part of the [Supertype Fellowship](https://fellowship.supertype.ai/) program, I highly encourage you to sign up for the program to get professional mentorship to guide you better in contributing for an open-source project (plus, you can get cool badges too!).

Looking forward to developing with you!

**Diva K**