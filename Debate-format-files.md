-------------------------------------------

_Note: Version 1.3 is currently in beta, so this information isn't yet applicable to most users. If you'd like to see the beta preview, you can [join the beta testing programme here](https://play.google.com/apps/testing/net.czlee.debatekeeper)._

-------------------------------------------

**Debatekeeper can time according to any format you like—not just the styles included in the app.**

You can get debate formats by either:
- **downloading** them from the [official repository](https://github.com/czlee/debatekeeper-formats), directly in the app
- **importing** them from a [debate format file that you wrote](Writing-your-own-custom-debate-format-file), or that someone sent to you.

To **download** other formats, look for this icon on the debate styles screen: ![search online icon](images/outline_travel_explore_black_24dp.png)

To **import** a format, find "Import file" on the options menu ("⋮") on the debate styles screen, and select the file you wish to import.

> Alternatively, to import a format, you can just open the XML file for the format on your device, which should send it to Debatekeeper.

If you can't find your format in the repository, you can write your own and import it into Debatekeeper. Debate formats are written in XML, according to the specifications on [this page](Writing-your-own-custom-debate-format-file). The fastest way to create a format is to grab an [existing format file](https://github.com/czlee/debatekeeper-formats/tree/main/formats) and modify it.

> _Note: As far as Debatekeeper is concerned, "debate style" and "debate format" are synonyms and used interchangeably._

About the official repository
-----------------------------
As of late 2021, the official repository is hosted at formats.debatekeeper.czlee.nz, which points to [this official repository of debate formats](https://github.com/czlee/debatekeeper-formats).

You can, and are encouraged to, submit your debate formats to this repository. All formats in that repository will become accessible to Debatekeeper users on version 1.3 or higher. Instructions are in that repository.

> _Note: Part of the reason I moved this to an online repository was that updating the app is a lot more consuming, and therefore much less frequent, than I originally thought. I don't really intend to update the app very much, so the idea is that accepting new formats to the repository will be faster for everyone._

Where debate format files are stored
------------------------------------
Debate format files are stored on an app-specific directory on your phone. You can import and delete them from within Debatekeeper. This directory will be deleted if you uninstall Debatekeeper, so if you have any custom formats of your own, you should keep a copy somewhere other within Debatekeeper.

(You can also use the Files Manager app on your phone to access the directory directly, if you know where to find it.)

**Note for long-time users:** As of version 1.3, Debatekeeper no longer checks the "debatekeeper" directory, and no longer treats custom formats differently to built-in formats. More information is available here: [Custom format changes in version 1.3](Custom-format-changes-in-version-1.3).

Configuring where Debatekeeper looks for downloads
--------------------------------------------------

If someone else starts running a Debatekeeper formats repository, you can change where the app looks for debate format files, under "Advanced config" from the downloads screen in Debatekeeper. I included the ability to change this in case the "official" repository goes stale in the future, and it's easier for someone else to start up a more current one.