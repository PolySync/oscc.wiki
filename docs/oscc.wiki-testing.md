# Introduction

Testing changes to a github wiki requires a local web server.

```
sudo apt-get install ruby ruby-dev make zlib1g-dev libicu-dev build-essential git cmake
sudo gem install gollum
sudo gem install rdiscount
cd oscc.wiki
gollum --ref maint/add-disclaimer
```