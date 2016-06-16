## Helpful Hyak Webpages

* The [Hyak Wiki](https://sig.washington.edu/itsigs/WIKI_for_Hyak_users)
* Check the current [Hyak load](https://depts.washington.edu/esciweb/hyak/ganglia/)
* [Reset your PRN](https://uwnetid.washington.edu/manage/?entrust) if you get the message `Sorry, that's not a good PRN`
* Change the appearance of your [bash prompt](http://www.cyberciti.biz/tips/howto-linux-unix-bash-shell-setup-prompt.html)

## Hyak Linux Scripts
Below are some helpful scripts for linux to automate some tedious log-in and file transfer processes.

### ssh Config File
The ssh Config file allows you to use short logins at the terminal. On your local machine, set up your own config file:
```sh
cd .ssh
ls
```

If a `config` file does not exist then:
```sh
touch config
```

Then edit the `config` file:
```sh
vi config
``` 

Press `i` to get into interactive mode, then add this to the file:
```sh
Host hyak hyak.washington.edu
    User <your hyak username>
    HostName hyak.washington.edu
    ControlPath ~/.ssh/master-%r@%h:%p
    ControlMaster auto
    ControlPersist yes
    Compression yes

Host union
    User <your csde account name>
    HostName union.csde.washington.edu

Host libra
    User <your csde account name>
    HostName libra.csde.washington.edu

Host nori
    User <your csde account name>
    HostName nori.csde.washington.edu
```

To close `vi`, press `esc` then `:wq`.

Now in the terminal window, you can log on to hyak just with:
```sh
ssh hyak
```

Once you are logged on to hyak, set up the config file there to easily switch between hyak and CSDE linux nodes. Follow the same procedures to open the `config` file on hyak, entering the following lines:
```sh
Host union
    User <your csde account name>
    HostName union.csde.washington.edu

Host libra
    User <your csde account name>
    HostName libra.csde.washington.edu

Host nori
    User <your csde account name>
    HostName nori.csde.washington.edu
```


### ssh Keyless Login
Setting up keyless login allows you to bypass having to enter your password every time you ssh. Unfortunately, this isn't allowed for Hyak, but is for the CSDE terminal servers and will save a lot of time in file transfers.

To get started, on your local machine type the following to generate a private-public linked key:
```sh
ssh-keygen -t rsa
```
If prompted for a file name or password, hit enter until a public key is created.

Now add that key onto your authorized key file on union.
```sh
ssh union mkdir -p .ssh
cat .ssh/id_rsa.pub | ssh union 'cat >> .ssh/authorized_keys'
```

Next, log in to Hyak and follow the similar two steps, but omit the mkdir step since you already made the directory:
```sh
ssh-keygen -t rsa
cat .ssh/id_rsa.pub | ssh union 'cat >> .ssh/authorized_keys'
```

Finally, test the passwordless logins between local-to-union and hyak-to-union.


### Aliases
Linux aliases are shortcuts in typing. In each of the alias listings below, one only has to typing what's on the left side of the equals sign will be shorthand for what's on the right side.

Login to hyak. Aliases here are stored in a file called either `.bashrc` or `.bash_profile` in your home directory. To take a look at what's currently in it:
```sh
cat .bashrc
```
If the command reads "no such file", then try it with the `.bash_profile` file.


To edit it, use the `vi` method from above, and add these aliases to your file.
```sh
alias camp='cd /gscratch/csde/camp'
alias campdat='scp /gscratch/csde/camp/data/*.min.rda libra:/net/proj/camp/data'
alias campest='scp libra:/net/proj/camp/est/*.rda /gscratch/csde/camp/est'
alias campscr='scp libra:/net/proj/camp/*.[Rs]* /gscratch/csde/camp/'
alias shell='qsub -q int -l walltime=10:00:00 -I'
alias build='qsub -q build -l walltime=01:00:00 -I'
```

The four aliases above: 1) change the working directory to our shared camp directory; 2) transfer any data files from Hyak onto the relevant shared folder on CSDE; 3) transfer estimation files from CSDE to Hyak; 4) transfer any R or bash shell scripts from CSDE to Hyak.

To test whether they were set correctly, `logout` and login again, then type `alias`.
