# 1 Clone the repo #
This one is easy:  
```
git clone git@github.com:Rahix/DummyProject.git DummyProject
```
# 2 Vagrant UP #
```
mkdir DummyVagrant
cd DummyVagrant
```
Then add two files into this repo:
 
1. [Vagrantfile](https://gist.githubusercontent.com/Rahix/f649f62602a386f795e9/raw/e6cd53647cc11046722aa53f61cdee3404943991/Vagrantfile)
2. [bootstrap.sh](https://gist.githubusercontent.com/Rahix/57d26e93230446dc41ed/raw/dfb8544f9e3c45d8b9d252a4853d8b3ca1cd556b/bootstrap.sh)

# 3 Grunt setup #
If you don't have it yet, install `node` (version around `0.10.33`) and run:  
```
npm install
sudo npm install -g grunt-cli
```
To compile the project, go into *client* directory and run `grunt`.

# 4 Our development system #

## 4.1 Rules ##

### 4.1.1 Nobody pushes onto master or development branch ###
Thats obvious ...

### 4.1.2 How to contribute ###
To do some awesome work, create an issue that describes what you want to do and that is set to you.
Then you have to make a branch:

Name | Purpose | Branched from
--- | --- | ---
feature-foobar | Adds a new feature | development
bug-foobar | Fixes a bug | development
hotfix-foobar | Does an urgent fix | master

The name of the branch should be mentioned in its correponding issue.

To get the work into master or development, you **have to** make a merge request, the @rahix is going to merge.
![Don't merge yourself](https://img.shields.io/badge/IMPORTANT-Don%27t%20merge%20it%20yourself!-red.svg)

That's it for the moment!
Have fun!