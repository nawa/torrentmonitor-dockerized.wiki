If your OS doesn't support docker native you can use virtual machine with vagrant. I have chosen `vagrant` instead of `docker-machine` because I had problems with shared folders using `docker-machine`.

1. Download this project from [torrentmonitor-dockerized.zip](https://github.com/Nawa/torrentmonitor-dockerized/archive/master.zip) or clone it using `git clone https://github.com/Nawa/torrentmonitor-dockerized.git`
2. Install Vagrant https://www.vagrantup.com/downloads.html
3. Install VirtualBox https://www.virtualbox.org/wiki/Downloads
4. Open `cmd` and go to the downloaded directory `torrentmonitor-dockerized/windows` whicn contains Vagrantfile file

		cd torrentmonitor-dockerized/windows
5. Run

		vagrant up

	And wait when the start will be finished
6. Open browser on page [http://localhost:8080](http://localhost:8080)
7. Enjoy

###Additional
Stop/Restart/Pause/Resume vagrant:
```bash
vagrant halt
vagrant reload
vagrant suspend
vagrant resume
```

If you will have critical problems with application you can try one of next
* Recreate application inside vagrant virtual machine by using

		vagrant provision

* Destroy vagrant virtual machine and start again

		vagrant destroy
		vagrant up