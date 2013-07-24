Feel free to add your experience!

### Arch Linux
You can install all but three languages from Arch Linux's repositories and AUR.
Note: `yaourt` has `--noconfirm` option.

    # pacman -S --needed bash boo clisp clojure fpc gawk gcc gcc-fortran ghc \
      go gprolog groovy llvm make mono nodejs ocaml octave parrot perl php \
      python r ruby scala tcl
    # yaourt -S algol68genie c-intercal coffee-script f2c gauche gforth icon \
      iverilog open-cobol pike regina-rexx-das rpl swi-prolog ucblogo vala

Three programs: [`jasmin`](http://sourceforge.net/projects/jasmin/files/jasmin/), [`pike`](http://packages.ubuntu.com/raring/pike7.8-core) and [`ucblogo`](http://packages.ubuntu.com/en/raring/ucblogo), may not install properly. Download them manually or run the following commands on Arch x86_64:

    # yaourt -S dpkg java-runtime
    # TMP=$(mktemp -d)
    # wget -O $TMP/ucblogo.deb http://ubuntu.mirror.cambrium.nl/ubuntu//pool/universe/u/ucblogo/ucblogo_5.5-2.1_amd64.deb
    # wget -O $TMP/pike.deb http://ubuntu.mirror.cambrium.nl/ubuntu//pool/universe/p/pike7.8/pike7.8-core_7.8.352-dfsg-7ubuntu1_amd64.deb
    # wget -O $TMP/jasmin.zip http://sourceforge.net/projects/jasmin/files/jasmin/jasmin-2.4/jasmin-2.4.zip/download
    # unzip $TMP/jasmin.zip -d $TMP
    # cp $TMP/jasmin-2.4/jasmin.jar .
    # dpkg -i --force-depends $TMP/pike.deb $TMP/ucblogo.deb

### OS X Mountain Lion with Homebrew

* https://github.com/sxua/quine-relay

### Amazon Machine Image (AMI)

* http://vedantmisra.com/2013/07/yusuke-endohs-amazing-quine-relay/
* http://thecloudmarket.com/image/ami-744b351d--quine-relay

### Vagrant

1. Make sure [Vagrant](http://www.vagrantup.com/) and [VirualBox](https://www.virtualbox.org/) are installed.
1. Checkout the project.
1. In its root folder create a `Vagrantfile` with these contents:
```ruby
require_relative 'src/code-gen.rb'

Vagrant.configure("2") do |config|

  config.vm.box = "raring32"
  config.vm.box_url = "http://cloud-images.ubuntu.com/vagrant/raring/current/raring-server-cloudimg-i386-vagrant-disk1.box"

  config.vm.provision :shell, :inline => "
    echo 'golang-go golang-go/dashboard boolean true' > preseed.conf
    sudo debconf-set-selections preseed.conf
  "

  apts = CodeGen::List.reverse.flat_map {|c| c.steps.map {|step| step.apt } }
  config.vm.provision :shell, :inline => "sudo apt-get install -y #{ (apts + ["tcc"]).compact.uniq.sort.join " " }"

end
```
1. Run `vagrant up` and the Ubuntu machine will be automatically built for you (~ 1GB download).
1. Follow the instructions to build the project
1. Enjoy!

##### Troubleshooting

Long "Waiting for VM to boot"?  
 -> forcefully power off the VM in the VirtualBox GUI and run "vagrant up" again.

#### Alternatives

* https://github.com/rabidgremlin/vagrant-quine-relay
* https://github.com/chiastolite/vagrant-quine-relay