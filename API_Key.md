# Finding API key

Download [Charles](https://www.charlesproxy.com/) and launch it.
 - Go to `Proxy -> Proxy Settings -> macOS` and disable `Enable macOS proxy`.
 - Next go to `Proxy -> Proxy Settings -> SSL Proxying Settings` and check `Enable SSL Proxying` and add each of the following locations:
   - api.amplitude.com
   - api-eu-west-01.foobot.io
   - api.foobot.io
   - blueair-settings.herokuapp.com

On your mobile device add your computer's IP address and the port you chose for Charles proxy (by default `8888`).
On iOS, this can be found in `Settings -> Wi-Fi -> [Network Name] (i) button -> HTTP Proxy -> Configure Proxy`
 - Set this to `Manual`
 - Set your computer's IP as the `Server`
 - Set the Charles proxy port (usually `8888`) as `Port`
 - Open the BlueAir app

On your computer tell Charles to allow the connection from this device.

On iOS, log in to the BlueAir app.

Back on your computer look for a `http://api.foobot.io` in the list and select one of the `/` entries as below then click `Contents`:

![API key](https://dl.dropboxusercontent.com/s/47qzsjbtfyqz4lw/API_Key.png)

Your API key is the one labelled `X-API-KEY-TOKEN`. TBD: This may actually be a globally shared API key between all BlueAir devices, however I would need someone else's API key to confirm this. At that stage I will add it to the code directly.