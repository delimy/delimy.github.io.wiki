Batocera supports screen rotation via its `display.rotate` property in the `batocera.conf` file. However when it's a touchscreen only the video output is rotated, not the input touch events. I created a quick & dirty fix for this issue:

1. create a user service bash script at `/userdata/system/services/touchscreen` with the following

```
#!/bin/bash

case "$1" in
	start)
		export DISPLAY=:0.0
		# Wait for xinput devices
		for i in {1..30}; do
			if xinput list --name-only 2>/dev/null | grep -q "ILITEK Multi-Touch-V5000"; then
				break
			fi
			sleep 1
		done

		# Give X time to finish init
		sleep 1

		#Apply touchscreen coordinate
		xinput set-prop "ILITEK Multi-Touch-V5000" "Coordinate Transformation Matrix" 0 -1 1 1 0 0 0 0 1
		;;

	stop)
		;;

	restart)
		"$0" stop
		"$0" start
		;;

	status)
		xinput list-props "ILITEK Multi-Touch-V5000"
		;;

esac
```

The script uses touchscreen device name `ILITEK Multi-Touch-V5000`. You can check yours from xterm with the command `xinput list`. The matrix here is for a 270 degree rotation.

2. make sure the above file is saved as `/userdata/system/services/touchscreen`, add don't forget to add execute permission:

```
chmod a+x /userdata/system/services/touchscreen
```

3. Enable this user service. This can be done from UI menu: Main Menu > Service > TOUCHSCREEN. Toggle it on.

Now your touchscreen input coordinates should match the video output.

A new Batocera issue is filed [here](https://github.com/batocera-linux/batocera.linux/issues/16590).