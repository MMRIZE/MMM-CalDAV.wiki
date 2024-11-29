Welcome to the MMM-CalDAV wiki!

# [[Step-By-Step Tutorial]]
1. Install
```sh
cd <Your MagicMirror directory>/modules
git clone https://github.com/MMRIZE/MMM-CalDAV
cd MMM-CalDAV
npm install
```

2. There would be `.env` (It would be hidden, so you should check it with `ls -al` or equivalent for your environment/OS)
<img width="549" alt="image" src="https://github.com/user-attachments/assets/b5648320-ee7b-49e8-858f-97b9f6b9f1a9">

If not there, copy it from `env.example`
```sh
cp env.example .env
```

3. Open your Synology Calendar. You can open it from your Synology Package Center Or installed app lists. Usually it will have `http(s)://<IP_OR_URL>:<PORT(5000 or 5001)>/?launchApp=SYNO.Cal.Application` as URL so you can open it on the browser.

You will see something like this.
<img width="1720" alt="image" src="https://github.com/user-attachments/assets/4efd4e74-e542-46ad-9f8a-90d670353b89">


4. Get the CadDAV account. Copy or memo the URL. Usually URL will have `http(s)://<IP_OR_URL>:<PORT_5000_OR_5001>/caldav/` format.
<img width="490" alt="image" src="https://github.com/user-attachments/assets/3814f372-74fe-4f76-bc58-2fa2d06e6496">

<img width="809" alt="image" src="https://github.com/user-attachments/assets/3d1e5631-cc13-4723-8e49-2382b9b722d3">


5. Back to the terminal. Open the `.env` file with your favourite editor. Then, fulfil these lines.
<img width="401" alt="image" src="https://github.com/user-attachments/assets/2c2d3e9c-eb30-49d5-b4cd-df22d4f83431">


6. Then configure the `MMM-CalDAV` module and the `calendar` module like this.
<img width="626" alt="image" src="https://github.com/user-attachments/assets/b8bb354d-dc4c-47e3-943a-1618895aa866">

> Carefully See the configuration of the `calendar` module.

7. Then run the MagicMirror. 
At the very first execution, some time would be needed for CalDAV calendars to be reflected on the screen. So, just stop the MagicMirror.

If CalDAV calendars would be success to be derived, the log will say something like this.
```txt
[2024-09-03 22:52:01.461] [LOG]   [CALDAV] File: SYNOLOGY_test.ics is refreshed.
``` 
And there be files to be hosted in the `service` directory like these;
<img width="547" alt="image" src="https://github.com/user-attachments/assets/53210a01-5179-4430-925c-ceec9663c476">

> I have two calendars, `My Calendar` and `test`, so there would be 2 hidden ics files generated, `service/.SYNOLOGY_My_20Calendar.ics` and `service/.SYNOLOGY_test.ics`.

> But the real URL consumed by the `calendar` module would be `http://localhost:8080/CALDAV/SYNOLOGY_test.ics`, don't be confused.

8. Rerun the MM again. Now on the screen, your hosting calendar will be served.
<img width="279" alt="image" src="https://github.com/user-attachments/assets/03680d1d-d780-4698-bbbd-182719dd29d3">


