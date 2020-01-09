Stratus AHRS is a standalone web interface that consists of a single folder. All that is needed to install it onto your [Stratux](http://stratux.me/) enabled Raspberry Pi is to copy the contents of this repository to `/var/www`, as outlined below.

_If you are unable to connect your Raspberry Pi to the internet, use the instructions below under [Offline Install](#offline-install)._

# Internet Enabled Install (Easier)

- Connect the Raspberry pi with Stratux on it to internet via the ethernet jack. Also connect your computer to the stratux wifi network that is created.
- [Login to the pi using ssh](https://github.com/cyoung/stratux/wiki/SSH-into-Stratux): (Password should be 'raspberry')

```unix
ssh 192.168.10.1 -l pi
```

- Refresh ethernet interface: (Password should be 'raspberry')

```unix
sudo ifdown eth0
sudo ifup eth0
```

- CD and make the proper directory:

```unix
cd /var/www/
```

- Clone this repository:

```unix
sudo git clone https://github.com/knicholson32/stratux_ahrs.git ahrs
```

_If you get a warning about server verification failure, check the time setting:_

```unix
date -R
```

_If it is incorrect, set using the following and try to clone again:_

```unix
sudo date -s "Jun 24 2018 13:20:12" # <Replace with the new date/time (to the second)>
```

_Alternatively, if setting the time does not work, clone using this command to disable SSL verification (**as a last resort!**):_

```unix
sudo git -c http.sslVerify=false clone https://github.com/knicholson32/stratux_ahrs.git ahrs
```

- Check that the files have been added to the ahrs folder:

```unix
ls ahrs
```

- Shutdown pi:

```unix
sudo shutdown –h now
```

- Install pi back in aircraft!
- Visit _`192.168.10.1/ahrs`_ on your iPhone in Safari when connected to stratux wifi.
- [Save an icon to the home screen](http://www.knowyourmobile.com/apple/iphone-4/15554/user-guide-how-save-websites-desktop-icons-your-iphone-4s).

**That's it! You're all set up**

# Offline Install

_If for some reason, you are unable to connect your Raspberry Pi to an ethernet connection, follow these install instructions instead. You will need to download this repository on a laptop and transfer it to the Raspberry Pi instead_

- On a laptop connected to the internet, [download this repository as a zip](https://github.com/knicholson32/stratux_ahrs/archive/master.zip) (and unpack the zip) or [clone using git](https://help.github.com/en/articles/cloning-a-repository)

- Connect the laptop to the Stratux wifi network and visit the [Stratux Status Page](http://raspberrypi.local/) to check the connection.

- Transfer the entire repository folder to the Raspberry Pi under `/var/www`. When completed, the `/var/www/ahrs` folder on the Raspberry Pi should contain the files in this repository (including index.html) directly. A few methods of transforming the folder are given below:

  - [FileZilla](https://filezilla-project.org/) _(requires download)_
  - [WinSCP](https://winscp.net/eng/index.php) _(Windows only, requires download)_
  - [SFTP Command](https://unix.stackexchange.com/questions/26934/using-sftp-to-transfer-a-directory) _(Linux and MacOX only, more difficult but no download required)_

Regardless of the transfer method chosen, the following configuration data will be useful:

```
Raspberry Pi User: pi
Raspberry Pi Password (default): raspberry
Remote Host Address: raspberrypi.local OR 192.168.10.1
Remote Path: /var/www/ahrs
```

_**Warning! Do not overwrite the contents of `/var/www` with the contents of this repository!** Doing so will overwrite important Stratux files. The files in this repository should be placed in `/var/www/ahrs`._

When the transfer is complete, ensure that the contents of this repository are in `/var/www/ahrs` directly. They should not be nested further (IE. `/var/www/ahrs/ahrs/index.html` ... would be incorrect).

- Install pi back in aircraft!
- Visit _`192.168.10.1/ahrs`_ or _`raspberrypi.local/ahrs`_ on your iPhone in Safari when connected to stratux wifi.
- [Save an icon to the home screen](http://www.knowyourmobile.com/apple/iphone-4/15554/user-guide-how-save-websites-desktop-icons-your-iphone-4s).

**That's it! You're all set up**
