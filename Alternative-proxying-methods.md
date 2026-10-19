
Rehike
Rehike
Repository navigation
Code
Issues
30
 (30)
Pull requests
3
 (3)
Discussions
Actions
Projects
Wiki
This repository was archived by the owner on Jul 3, 2026. It is now read-only.
Alternative proxying methods
Taniko Yamamoto edited this page on Oct 24, 2023 · 1 revision
Using Rehike on 127.0.0.1 is less than ideal. Video playback won't even work out without a browser extension to disable CORS!

So the fix is to just get it onto studio.youtube.com. This will let you play videos normally and do other cool things like log in.

Getting Rehike to work is a bit of a challenge, since you basically have to man-in-the-middle attack yourself in order to override the server. Sometimes, it isn't possible to use Rehike via the hosts file method, in which case there are some alternative methods that can be used.

Using Fiddler (Windows only)
Fiddler is a proxy program that allows you to do just this. Unfortunately, it is .NET-based and therefore only works on Windows. Still, it is a good alternative method, and one that we used early on in development of Rehike.

Download Fiddler
The installer site has some really annoying design to it that makes Fiddler seem like a paid software, but fortunately it is free.

Just enter some fake information like this on it and it will let you by no problem.

Fuck the Fiddler website. It doesn't ask you for any email verification, so you don't need to provide that authentically. Just lie about everything.

Once you have Fiddler, install it like any other program.

Then you'll get scared by seeing its UI. It is quite a mess, but Fiddler is actually fairly user-friendly for this type of software. So here are the steps you'll need to take to get everything working.

You can ignore that initial popup you'll get when opening the program, that talks only about getting it working with UWP programs.

You'll want to open the options panel first, and then enable SSL certificates within the program.

Open Tools -> Options in the Fiddler menubar

In the "Options" window, under the "HTTPS" tab, check "Capture HTTPs CONNECTs" and "Decrypt HTTPS traffic" checkboxes.

Once you're done with this step, you'll want to set up an AutoResponder rule. Set up the AutoResponder per the screenshot:

Under the "AutoResponder" tab on the right pane, click the checkboxes that say "Enable rules" and "Unmatched requests passthrough", and then click the "Add rule button".

In the Rule Editor, fill out the top and bottom fields with the following, respectively:

REGEX:^https://studio.youtube.com/(.*)
http://127.0.0.1/$1
Make sure to hit save!

After this task is done, you can attempt visiting studio.youtube.com. You should see the old YouTube layout appear, but if you don't, common problems are detailed below.

⚠️ Problem notice!! ⚠️
If you're seeing the new layout, then your browser's traffic is likely not running through Fiddler at all. Try restarting your browser completely, and if the issue persists, look up details on how to proxy traffic on that browser. This issue can also be indicative of the following issue, especially on Firefox-based browsers.

If you see a screen like this one, mentioning a security error and not letting you through, then you will need to manually install an SSL certificate.

A notice thrown by the browser in lieu of the page warning about a possible security breach.

About automatic certificate installation
Fiddler attempts to automatically install the SSL certificates in order to hijack local resolution of YouTube's domain.

For what we've observed, this seems to usually work fine for all mainline browsers: standard/ESR Firefox, and Google Chrome, specifically. It doesn't seem to be able to automatically install certificates for any other browser.

How to manually install certificates (fixing the security error)
Firstly, you will need to open the Fiddler options (Tools -> Options) once again. Go back to the HTTPS tab and follow the instructions in the screenshot:

In the Fiddler HTTPS tab, open the "Actions" menu and click "Reset All Certificates", and then open it again and click "Export Root Certificate to Desktop".

For safe measure, it's recommended that you invalidate the previous certificates used by clicking "Reset All Certificates" first. Then you want to export the certificate to your desktop in order to install it in your browser.

Then, please read this section for more details. You'll need to in order to know how to install it into your browser, for example.

Optimising Fiddler & more!
When you first open Fiddler, it will use very little RAM (especially in comparison to similar programs, such as Charles). However, over time, it will grow in size to become several gigabytes as it will store every request it can pick up. You probably don't want this.

The first mitigation is to limit the number of requests stored. This can be done with a simple dropdown switch in the Fiddler GUI:

The dropdown menu in the middle of the top row of the Fiddler GUI, labelled "Keep: <number> sessions".

It's recommended to limit this to only 100 sessions, since you aren't using Fiddler for its intended development purposes.

And the extreme solution: Change Fiddler's script to keep it at a minimum at all times! In the "FiddlerScript" tab on the right pane, search for the following function and add the mentioned code:

static function OnBeforeResponse(oSession: Session) {
    if (m_Hide304s && oSession.responseCode == 304) {
        oSession["ui-hide"] = "true";
    }
    
    // Add this code to the end of the function:
    try {
        UI.actRemoveAllSessions();
    }
    catch (e) {}
}
And finally, if you don't want the Fiddler icon to appear in your taskbar at all times, you don't have to have it there! Just press CTRL + M while Fiddler is focused and it will minimise to the system tray.

Using mitmproxy (Windows, Linux, and macOS)
If you're using Linux or macOS, mitmproxy is the recommended alternative solution. It is based on Python, so you may need to additionally install that as a prerequisite.

Installation instructions on their website
For Rehike-specific use, you want to set up a script like this. Copy/paste this and replace information if needed:

import mitmproxy.http
        
class RehikeMitmproxyRedirecter:
    def __init__(self):
        print("Using Rehike Redirecter.")
    
    def request(self, flow: mitmproxy.http.HTTPFlow):
        if "studio.youtube.com" in flow.request.pretty_host:
            flow.request.host = "127.0.0.1"
            flow.request.port = 80
            flow.request.scheme = "http"
    
addons = [ RehikeMitmproxyRedirecter() ]
At least from our testing on Windows, mitmproxy is known to cause issues with some WebSocket traffic, such as uploading images to Discord chats. In order to correct this, the following launch command must be used:

mitmproxy -s <your redirecter script>.py --no-http2 --tcp \!\(studio.youtube.com\)
Pages 8
Find a page or section…
Home
Alternative proxying methods
Using Fiddler (Windows only)
Download Fiddler
⚠️ Problem notice!! ⚠️
About automatic certificate installation
How to manually install certificates (fixing the security error)
Optimising Fiddler & more!
Using mitmproxy (Windows, Linux, and macOS)
Installation instructions on their website
Frequently Asked Questions
I can connect to Rehike, but nothing loads
Installation
Running Apache as user on Windows
Update Rehike
Version support
Clone this wiki locally
