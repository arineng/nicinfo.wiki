# On Linux / Unix systems with Ruby 2.1 or higher

## As a Ruby Gem

The best way to get NicInfo is as a Ruby gem. To do so, issue the following command: `gem install nicinfo`

Once it is installed, try `nicinfo -h`

NicInfo ships with a set of RDAP bootstrap files from the IANA. However, these files are always changing,
and you may wish to update them from time to time: `nicinfo --iana -V`

## As Source from Git

Follow the instructions [here](Building-and-Testing)