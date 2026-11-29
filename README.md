# wrongulator

A silly webapp to see who is wrong about what

## Prerequisites

* node 4.x or higher
* npm 2.x or higher

## Clone or download it

## Configure it

Edit the `config` section of `wrong.js`; replace all the field values here with ones you want to set up.

* For each entry in `imageLookupTbl`, the following applies:
  * The name of the entry (e.g. 'ron' and 'ronda') is the name of the person as they will appear in the drop-down menu
    * Under that name, `pic` refers to the path of the picture, relative to the wrongulator root path.  In this example, the images directory will be the one in the source tree.  You can place it (the pictures) anywhere you like, as long as pic references it correctly.
    * For best results, each image should have a 4x3 aspect ratio, and have some room at the top where black text with white shadow will show nicely.
    * The 'title' field will be the title of the HTML page generated.
* Now make the config true by placing the picture files you are going to use where your config says they are.
* The port is the port number at which the wrongulator service will listen.
* The default caption is what will be shown if you do not provide a query.
* Once the wrongulator is running, I recommend checking that each of the images in your drop-down list displays correctly; it is easy to slightly mistype filenames.

### Example config -- should work out of the box, using the images in the `images` directory

```
const config = {

    imageLookupTbl : {
	ron: {
	    pic: "../images/ron01.jpg",
	    title: "Weasley is clueless!"
	},
	ronda: {
	    pic: "../images/ronda01.jpg",
            title: "Ronda has no idea!"
	},
	trump: {
	    pic: "../images/trump01.png",
	    title: "The Donald is wise."
	}
    },
    port: 3000,
    defaultCaption : "You are wrong."
}
```

## Run it

A sample bash script to run it is provided in bin/wrongulator.sh

## Use it

Browse to ```http://my.website.com:<portnumber>/wrongform, where <portnumber> is the port number you are serving it on -- default is 3000.```

## Daemonize it

Here is how I have done it on a venerable Linux box.

- Placed the repo at a directory /home/philipb/src/wrongulator using git.
- README.md and wrong.js and other artifacts are now within the directory /home/philipb/src/wrongulator
- Edited configuration and file contents in /home/philipb/src/wrongulator so it has the pictures I want 
- from the repo, copied over bin/wrongulator.sh and placed it at /usr/local/bin.  Renamed it as run_wrong.sh and edited to taste.  Ensured it was executable by the root user.

I created a file called wrongulatord.service, with contents as follows:

```
[Unit]
Description=Wrongulator
After=multi-user.target

[Service]
Type=simple
WorkingDirectory=/home/philipb/src/wrongulator
ExecStart=/usr/local/bin/run_wrong.sh
Restart=on-failure
RestartSec=10
KillMode=process

[Install]
WantedBy=multi-user.target
```

Note above: 
I set the working directory to whare I've placed the repo and modded it, including editing its config and placing the image files I want under images. (/home/philipbb/src/wrongulator)

And I've made its ExecStart be the run_wrong.sh file that I've placed at /usr/local/bin

Now to let systemd know about the service and start and enable it:

```
philipb@compy~$ sudo systemctl daemon-reload
philipb@compy:~$ sudo systemctl enable wrongulatord.service
philipb@compy:~$ sudo systemctl start wrongulatord.service
```
Congratulations, it's daemonized and running.





