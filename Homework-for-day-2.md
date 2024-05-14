## Order Notecards and pen
## Prepare for tool time game (Day 2)
*  Given an objective
> Which tool will solve this problem?
*  Given an output
> What created this?
> Bonus, what switch was used?
## Tools Note Cards
## Concept
> 25% of tools questions can be answered by knowing the command syntax
> You need a list of exam-specific tools
> > * Linux command line handbook
> > https://flaviocopes.com/access/
> > * Sec+ 701 narrowed down mixed [Link](https://github.com/deanbushmiller/securityplus/wiki/Command-line-tools)
##  Notecard
> Front
> > Tool name
> Back
> > Purpose
> > PLATFORM: NIX / WIN / MAC
> > Builtin / Install
> > > Github
> > > Open
> > > Proprietary
> > Help switch
> > > Nix command line guessing
> > > > man tool name
> > > > -h
> > > > --help
##  Is it  good / bad software?
> 1. Hash the software or file
> > Win
> > > CertUtil
> > > > CertUtil -hashfile pathToFileToCheck [HashAlgorithm]
> > > > CertUtil -hashfile C:\TEMP\MyDataFile.img MD5
> > Mac
> > > md5 [filename]
> > > Got brew? Better but not installed
> > > > Brew install md5sha1sum
> > Linux
> > > md5sum [filename]
> > > Better but not installed
> > > > sudo apt install gtkhash
> 2. Compare the hash
> > From original site example putty
> > * https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html
> > * FREE AND NOT CURRENT
> > https://www.hashsets.com/nsrl/national_software_reference_library_search.php
> > * PAID AND UP TO DATE
> > https://www.hashsets.com/subscription-overview/
> > * I think it is bad
> > https://www.virustotal.com/gui/home/upload
## Algorithms, Cryptography and Wi-Fi 
> Some of the biggest misconceptions in cyber security are around cryptography and Wi-Fi
> Let's minimize that by learning our algorithms and their use
> Homework
> > * Wireless security reading
> > https://learning.oreilly.com/library/view/cwna-certified-wireless/9781119734505/c17.xhtml#head-2-239
> > * Know your current standards
> > * Cryptography
> > https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation