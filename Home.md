## MetalCow's LAMP ( with Laravel ) on Docker + Vagrant

###What is it ?
This project can act as a boilerplate for Laravel Projects. It can be setup in a matter of 3 commands so one can quickly start development. It also does not touch your actual OS but runs in a virtual machine so you can isolate the environment.

###Purpose
MetalCow needed a small LAMP Stack and the ability to test on local machines as though it were a production environment. Thus we needed technologies like Vagrant and Docker to power this. Vagrant allows the quick setup and run of a virtual machine, based on Vagrant boxes. Vagrant boxes are prebuilt virtual machine images that one can specify to have run. Docker is then used inside Vagrant to containerize the Apache and MySQL applications, making setting up an ease.
