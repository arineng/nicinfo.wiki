### What does the "Nic" in NicInfo mean?

Nic, or NIC, is a term meaning Network Information Center. Many Domain Name Registries (DNRs) and Regional Internet Registries (RIRs) have the term "NIC" embedded in their name.

### What version of Ruby does NicInfo require?

2.1 or higher. Many of the underlying libraries needed by NicInfo only work on "modern" versions of Ruby, hence the lack of support for Rubies less than 2.1.

### Does NicInfo run on Linux and/or other Unixes?

Most likely as long as you have the correct version of Ruby. See [the page on installing](Installing) for more information.

Continuous Integration for Linux is provided by Travis CI, and the latest build can be found [here](https://travis-ci.org/arineng/nicinfo).

### Does NicInfo run on Windows?

Some old versions did and some did not. Versions after December 2017 (higher than 1.2.2) should work on Windows with Ruby installed via RubyInstaller. Most versions, historic or not, should work on the Windows Subsystem for Linux (WSL) found in Windows 10.

Continuous Integration with Windows+RubyInstaller is provided by Appveyor, and the latest build can be found [here](https://ci.appveyor.com/project/anewton1998/nicinfo).

See [the page on installing](Installing) for more information.

### Does NicInfo run on MacOS?

Yes. But you should be careful to have a version of Ruby that is both modern and compiled against a newer version of OpenSSL.

See [the page on installing](Installing) for more information.

Continuous Integration for MacOS is provided by Travis CI, and the latest build can be found [here](https://travis-ci.org/arineng/nicinfo).