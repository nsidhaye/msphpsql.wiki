Welcome to the msphpsql wiki!

Interested links : 
[installing-dependencies](https://docs.travis-ci.com/user/installing-dependencies/)

## Support
Travis CI supports (for public Repo) following Linux Distro [CI-Env:](https://docs.travis-ci.com/user/ci-environment/) 

 1. Ubuntu 12.04 LTS Server Edition 64 bit
 2. Ubuntu 14.04 LTS Server Edition 64 bit.

Travis CI supports Mac too but for private repo.

If you want latest like Ubuntu 16 then better to use Docker Env. 
Basically we can create docker & push and then use that [docker](https://docs.travis-ci.com/user/docker/) in Travis-ci

> Need to check as per quick analysis docker is available for paid support. But no harm in trying as Trusty Environment (which is available for both private & public) mentioned about [docker](https://docs.travis-ci.com/user/trusty-ci-environment#Docker).


>`sudo: required`
`dist: trusty`
`language: php`
`services:`
`  - docker`

## Docker problem
[centos-7-with-travis-ci](http://stackoverflow.com/questions/32535195/how-to-run-tests-on-centos-7-with-travis-ci)

We can try Xenial Xerus image which is having PHP 7

## PHP
PHP runtimes are built using php-build.
