## Supported platforms

- OACIS server
  - *nix OS
    - Mac OS X, Ubuntu, and CentOS are extensively tested.
    - Windows is not supported. (Cygwin is not supported either.)
      - For windows users, an installation instruction on a virtual machine is provided below.
  - We strongly recommend you to launch OACIS within an intranet.
    - This is because OACIS can execute an arbitrary command as a simulator. If a malicious user have an access to OACIS, he/she can crack the computational hosts.
    - To avoid security problems, we recommend you to run OACIS in an intranet and limit user access using firewall.
- Computational server
  - *nix OS
    - Mac OS X, Ubuntu, and CentOS are most extensively tested. It should work on any *nix systems including cygwin as long as they have bash.
- Client
  - Google chrome and Firefox are tested. We believe it will work on other modern browsers such as Safari or IE10.

## Quick Installation using a virtual machine

In order to quickly prepare OACIS environment, one easy way is to use a virtual machine.

1. Install [virtual box](https://www.virtualbox.org/)
2. Download _Ubuntu 14.04 64bit_ virtual machine image from [here](http://virtualboximages.com/Ubuntu+14.04.01+amd64+Desktop+VirtualBox+VDI)
3. Start the downloaded Ubuntu virtual machine
  - Initial root password is "adminuser". Change the root password on your responsibility.
4. On the linux machine, download the installation script from [here](https://gist.github.com/ymurase/fbb924dc85e12f0781d4) and run it.

## Manual installation

### installing prerequisites

- Ruby 1.9.3 or later. (1.9.3 is extensively tested.)
- MongoDB 2.4 or later. [official page](http://www.mongodb.org/)
- bundler (http://bundler.io/)
  - this is a tool to manage Ruby libraries.

#### An installation procedure for Mac OS X

If you are using [homebrew](http://brew.sh/) as a package manager, installation is easy.

- Install ruby using rbenv and ruby-build

  ```sh
  brew install rbenv        # install rbenv
  echo 'if which rbenv > /dev/null; then eval "$(rbenv init -)"; fi' >> ~/.bashrc  # set up for rbenv
  brew install ruby-build   # install ruby-build
  rbenv install ruby-1.9.3  # install ruby-1.9.3
  rbenv rehash              # rbenv rehash must be called after installing new version of ruby
  rbenv global ruby-1.9.3   # set ruby-1.9.3 as a default version
  ```

  - Please make sure that the correct version is installed.

    ```sh
    ruby --version  # => ruby 1.9.3p547 ....
    ```

- Install mongoDB

  ```sh
  brew install mongo    # install mongodb
  launchctl load ~/Library/LaunchAgents/homebrew.mxcl.mongodb.plist  # launch MongoDB daemon when you login
  ```

  - The exact command of `launchctl` is shown when you run `brew info mongo`.
  - Please make sure that "mongod" process is running after install. Run `ps aux | grep "[m]ongod"`, and you will find a _mongod_ process.
- Install bundler gem by the following command.

  ```sh
  gem install bundler
  ```

### Setting up OACIS

1. clone the repository on your machine and checkout the master branch

  ```sh
  git clone -b master https://github.com/crest-cassia/oacis.git
  cd oacis
  ```

  1.1. Run the following command. You can check if prerequisites are installed correctly.

  ```sh
  ./bin/check_oacis_env
  ```
  [[images/installation/check_oacis_env.png|align=center]]

2. install dependent libraries (ruby gems) using bundle command

  ```sh
  bundle install --path=vendor/bundle
  # dependent libraries are installed into vendor/bundle directory
  ```

3. launch daemons
  ```sh
  bundle exec rake daemon:start
  ```
  - to stop the daemons,

    ```sh
    bundle exec rake daemon:stop
    ```
  - to restart daemons,

    ```sh
    bundle exec rake daemon:restart
    ```
4. Visit [http://localhost:3000](http://localhost:3000) using a browser. You'll find a top page of OACIS!!
  [[images/installation/after_install.png|align=center|width=500px]]

5. You can verify that "worker" process is also running. Click "Jobs" link in the navigation bar (a black bar on top of the page).
  - You'll find a message "Worker process is running" near top if the worker processes are running properly.

### Setting up Firewall

OACIS does not provide any user authentication. Therefore, it is accessible from any host in the network by default.
We recommend you to set up firewall to prevent unintended user to access your server.

OACIS uses port 3000 and MongoDB uses 27017 by default.
If you set up firewall so that these ports are accessible only from localhost, other malicious users can not access the server.

#### SSH port forwarding
You can access OACIS via SSH port forwarding from another host even after you set up the firewall.
If OACIS is running on "server.example.com" for example, the following command forwards the port 3000 of server.example.com to localhost:3000.

```sh
ssh -N -f -L 3000:localhost:3000 server.example.com
```

After running this command, you can access OACIS at http://localhost:3000.

#### Setting up firewall for Mac OS X
(This is one of the ways to set up firewall. The procedure may depend on each environment.)
- You can set up firewall at "System preferences"->"Security & Privacy"->"Firewall".
  - Enable firewall.
  - Click "Advanced". Set "ruby" to "Block incoming connections".
- If you install MongoDB using homebrew, connections from other host are denied by default.

## (Optional) Advanced setting

- You can change the MongoDB database by editing `config/mongoid.yml`.
  - to change the database name, edit [development]-[sessions]-[default]-[database] field. Its default value is "oacis_development".
  - to change the MongoDB host and port, edit [development]-[sessions]-[default]-[hosts] field. Its default value is "localhost:27017".
