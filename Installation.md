*NOTE: The contents of this page are very likely obsolete.*

Feel free to add your experience!

### Additional information about quine-relay on Arch Linux

* Just install [quine-relay](https://aur.archlinux.org/packages/quine-relay/) from the AUR. (Check the comments, I'm sure it's fixable somewhere down in there.)

* Run `quine-relay` to start compiling the files in ~/.quine-relay.

If there should be problems with installing one of the packages, report a bug at https://bugs.archlinux.org/ for the official packages, or leave a comment for the relevant package at https://aur.archlinux.org/.

### OS X Mountain Lion with Homebrew

* https://github.com/sxua/quine-relay

### Amazon Machine Image (AMI)

* http://vedantmisra.com/2013/07/yusuke-endohs-amazing-quine-relay/
* http://thecloudmarket.com/image/ami-744b351d--quine-relay

### Vagrant

1. Make sure [Vagrant](http://www.vagrantup.com/) and [VirtualBox](https://www.virtualbox.org/) are installed.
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

### Google Cloud VM

A Google Cloud VM with these settings was able to work:

* e2-standard-16
* 100 gb disk
* Ubuntu 22.10

You could probably get by with 20 gb disk. You could probably get by with a smaller e2 machine. I ran `sudo apt update` and then ran through the `1. Install all interpreters/compilers.` steps in the README, then `make`, and it worked!