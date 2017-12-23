## As a Ruby Gem

The best way to get NicInfo is as a Ruby gem. To do so, issue the following command: `gem install nicinfo`

Once it is installed, try `nicinfo -h`

NicInfo ships with a set of RDAP bootstrap files from the IANA. However, these files are always changing,
and you may wish to update them from time to time: `nicinfo --iana -V`

## As an OS Package

OS packages are no longer provided as they were troublesome and mostly broken. If you don't want to install from
source, install using the Ruby gem method above. If you're OS doesn't provide a modern, compatible version of Ruby
then use [Ruby Version Manager](https://rvm.io/) to install a newer version of Ruby and then install NicInfo as a
gem.

## As Source from Git

To get the source, issue the following git command.

```
git clone https://github.com/arinlabs/nicinfo.git
```

Once cloned, place the bin directory in your shell's execution path or refer directly to "nicinfo" 
with a path when running the program.

NicInfo requires the netaddr package in Ruby. Here's how to install it:

```
gem install netaddr --user-install
```

Once installed, use the -h option to view the help: `nicinfo -h`

NicInfo ships with a set of RDAP bootstrap files from the IANA. However, these files are always changing,
and you may wish to update them from time to time: `nicinfo --iana -V`