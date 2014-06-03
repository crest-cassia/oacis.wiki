## Supported platforms

- OACIS server
  - *nix OS
    - Mac OS X, Ubuntu, and CentOS are most extensively tested.
  - We strongly recommend you to launch OACIS within intranet.
    - This is because OACIS can execute an arbitrary command in principle. If a malicious user have an access to OACIS, he/she can crack the computational hosts.
    - To avoid security problems, we recommend OACIS to be operated in intranet and limit user access using firewall.
- Computational server
  - *nix OS
    - Mac OS X, Ubuntu, and CentOS are most extensively tested. It should work on any *nix systems including cygwin as long as they have bash.
- Client
  - Google chrome and Firefox are tested. It will work on other modern browsers such as Safari or IE10.

## Prerequisites for OACIS server

- Ruby 1.9.3 or later. (1.9.3 is extensively tested.)
- MongoDB 2.4 [official page](http://www.mongodb.org/)
- bundler (http://bundler.io/)

### An installation procedure for Mac OS X

If you are using [homebrew](http://brew.sh/) as a package manager, installation is easy.

- Install ruby using rbenv and ruby-build

  ```sh
  brew install rbenv        # install rbenv
  echo 'if which rbenv > /dev/null; then eval "$(rbenv init -)"; fi' >> ~/.bash_profile  # set up for rbenv
  brew install ruby-build   # install ruby-build
  rbenv install ruby-1.9.3  # install ruby-1.9.3
  rbenv rehash              # rbenv rehash must be called after installing new version of ruby
  rbenv global ruby-1.9.3   # set ruby-1.9.3 as a default version
  ```

  - Please make sure that the correct version is installed.

    ```sh
    ruby --version  # => ruby 1.9.3p547 ....
    ```

- Install mongo

  ```sh
  brew install mongo    # install mongodb
  launchctl load ~/Library/LaunchAgents/homebrew.mxcl.mongodb.plist  # launch MongoDB daemon when you login
  ```

  - The exact command of `launchctl` is shown when you run `brew info mongo`.
  - Please make sure that "mongod" process is running. Run `ps aux | grep "[m]ongod"`.
- Install bundler gem by the following command.

  ```sh
  gem install bundler
  ```

## Setting up OACIS

1. clone the repository on your machine and checkout the master branch

  ```sh
  git clone -b master git@github.com:crest-cassia/oacis.git
  cd oacis
  git checkout master
  ```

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
5. You can verify that "worker" process is also running. Click "Jobs" link in the navigation bar (a black bar on top of the page).
  - You'll find a message "Worker process is running" near top if the worker processes are running properly.

## Security

OACIS does not provide any user authentication. Therefore, it is accessible from any host in the network by default.
