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
1. Will come soon(Vagrantfile)
2. Will come soon(bootstrap.sh)

# 3 Our development system #

## 3.1 Rules ##

### 3.1.1 Nobody pushed onto master or development branch ###
Thats obvious ...

### 3.1.2 How to contribute ###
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