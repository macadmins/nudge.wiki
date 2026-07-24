# Deploying and Configuring Nudge with Jamf Pro

## Contents
- [Best-effort Support](#best-effort-support)
- [Presentations](#presentations)
- [Plan Your Deployment Strategy](#plan-your-deployment-strategy)
- [Configuration Methods](#configuration-methods)
- [Notifications](#notifications)
- [Packages](#packages)
- [Smart Group](#smart-group)
- [Configuration Profile](#configuration-profile)
- [Policy](#policy)
- [Patch Management Software Title](#patch-management-software-title)
- [General Resources](#general-resources)

---

## Best-effort Support

Please join us over in the Mac Admins Slack [#nudge-jamf](https://slack.com/app_redirect?channel=C02KPHZ7MDX) channel where we'll do our best to help you implement Nudge in your Jamf Pro environment.

---

## Presentations

- JNUC 2021
  - ["Nudge" users to keep macOS up-to-date with Jamf Pro](https://rumble.com/vnqm8k-nudge-users-to-keep-macos-up-to-date-with-jamf-pro.html)
  - [Nudge v1.1.0 Features](https://rumble.com/vlsp5h-nudge-v1.1.0-features.html)
- MacAdmins Campfire Sessions 2021
  - [Updating macOS - a Nudge in the right direction](https://psumac2021.sched.com/event/iLZU/updating-macos-a-nudge-in-the-right-direction)
- PSU MacAdmins 2023
  - [Creating Positive Update Experiences Using Nudge and Jamf – Alexander Smith](https://www.youtube.com/watch?v=knyOuZjG1Gg&t=275s&pp=ygUKbnVkZ2UgamFtZg%3D%3D)

---

## Plan Your Deployment Strategy

### Understanding Nudge
Ensure you understand what Nudge _is_ and what Nudge is **not**:

> Nudge is an multi-linguistic application, offering custom user deferrals, which **strongly encourages** macOS updates. Written in Swift 5.5 and SwiftUI 5.2, Nudge will only work on macOS Big Sur 11 and later.
>
> Rather than trying to install updates via the macOS built-in `softwareupdate` binary, Nudge prompts users to install updates via Apple approved / tested methods: **System Preferences > Software Update** and major application upgrades via the standalone macOS installer (i.e., Install macOS Monterey.app).

While Nudge will compare a Mac's currently installed version of macOS to the value you set for Nudge's `requiredMinimumOSVersion`, before deploying Nudge to computers with Jamf Pro, review the computers' **Inventory > Software Updates** to ensure the update users are being prompted to install is available.

---

## Configuration Methods
### Configuration Profile vs. Local JSON

Carefully review [Nudge Preferences](https://github.com/macadmins/nudge/wiki/Preferences) and determine if deploying either a Configuration Profile (the standard approach, Option No. 2) or local JSON (a non-standard approach, Option No. 3) will best meet your needs. 

| Option | Nudge.app | LaunchAgent | Preference |
|--------|-----------|-------------|------------|
| <center>1</center> | <center><img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/PKG%20icon.png" width="100"></center> <br /> Nudge-1.1.10.x.pkg | | <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Firefox%20icon.png" width="100">  <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Terminal%20icon.png" width="100"> <br /> <center>Local Testing</center> |
|  <center>2</center> | <center><img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/PKG%20icon.png" width="100"></center> <br /> Nudge_Suite-1.1.10.x.pkg | <center>Included in<br />`Nudge_Suite-1.1.10.x.pkg`</center> | <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Jamf%20Pro%20icon.png" width="100">  <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Configuration%20Profile%20icon.png" width="100"> <br /> <center>Jamf Pro JSON Schema</center> |
|  <center>3</center> | <center><img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/PKG%20icon.png" width="100"></center> <br /> Nudge-1.1.10.x.pkg | <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Terminal%20icon.png" width="100"> <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/PLIST%20icon.png" width="100"> <br /> <center>Nudge Post-install script</center> | <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Terminal%20icon.png" width="100"> <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/JSON%20icon.png" width="100"> <br /> <center>Nudge Post-install script</center> |
|  <center>4</center> | JAMF App Catalog <br />Nudge | <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/PKG%20icon.png" width="100"> <br /> <center>Nudge_LaunchAgent_1.0.1.pkg</center> | <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Jamf%20Pro%20icon.png" width="100">  <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Configuration%20Profile%20icon.png" width="100"> <br /> <center>Jamf Pro JSON Schema</center> |

#### Option No. 1: Local Testing

When you are first testing Nudge, please see: [Local JSON > Proof-of-concept](https://github.com/macadmins/nudge/wiki#local-json).
	
Once you're satisfied with your Nudge configuration on your local test Mac, it's time to deploy to your testing group.

<hr width="50%" />

#### Option No. 2: Configuration Profile
> Standard Approach

Every release of Nudge includes a [`LaunchAgent` package](https://github.com/macadmins/nudge/blob/main/README.md#scheduling-nudge-to-run), which we see in **Option No. 2**. This `LaunchAgent` will open Nudge every 30 minutes — on the hour and half-past the hour.  You will still need to deploy the Nudge app itself,  and with this option, a [Jamf Pro JSON Schema to deploy a Configuration Profile](#configuration-profile) for Nudge's settings.
- If you deploy a standard Configuration Profile, **it must be signed** or it *will be* modified by Jamf Pro. (See: [Creating a Signing Certificate Using Jamf Pro's Built-in CA to Use for Signing Configuration Profiles and Packages](https://www.jamf.com/jamf-nation/articles/649/).)

<hr width="50%" />

#### Option No. 3: Nudge Post-install Script
> _Non-standard_ Approach

Leverages the [Nudge Post-install](https://github.com/dan-snelson/Nudge-Post-install/wiki) script deployed via the Jamf Pro Script Payload to create:
- **LaunchAgent:** Opens Nudge 
- **LaunchDaemon:** Redirect Logs
- **Local JSON:** Configures Nudge
- **Hides Nudge:** Finder & Launchpad
- **Reset function:** Policy Script Parameter

> **Note:** All support for this workflow should be asked by opening an [issue](https://github.com/dan-snelson/Nudge-Post-install/issues). Also, you should be comfortable editing scripts when using this option.


The remainder of this article focuses on the standard approach to configure Nudge, **Option No. 2**.

<hr width="50%" />

#### Option No. 4: JAMF App Catalog + LaunchAgent PGK
> _DRAFT_ Approach

Leverages the JAMF App Catalog to keep the main Nudge package up to date. (Nudge-xxxx.pkg)

**Note:** The JAMF App Catalog deployment does NOT include the Launch Agent or Logger.

1. Deploy "Nudge" via the JAMF App Catalog too the target computer group. [App Installers](https://learn.jamf.com/en-US/bundle/jamf-pro-documentation-current/page/App_Installers.html)

2. Deploy the "Nudge Launch Agent" via a JAMF Policy 
* Download "Nudge_LaunchAgent-xxx.pkg" from the latest github release.
* Upload the LaunchAgent Package to your JAMF Instance
* Create a new Policy that deploys the package

3. Create a [Configuration Profile](#configuration-profile) to configure Nudge

---
The remainder of this article focuses on the standard approach to configure Nudge, **Option No. 2**.
---

## Notifications

If you intend to use Nudge's ability (`1.1.7` or later) to [block application launches](https://github.com/macadmins/nudge/wiki/optionalFeatures#attemptToBlockApplicationLaunches---type-boolean-default-value-false-required-no) once the required installation date has passed, first enable macOS Notifications for `com.github.macadmins.Nudge` in Jamf Pro.

![Application launch blocked](https://user-images.githubusercontent.com/16665557/172008357-845e886f-ff82-43ee-98ed-de524ab7b3c8.png)

![Jamf Pro Notification for `com.github.macadmins.Nudge`](https://user-images.githubusercontent.com/24623109/172053649-f20b9158-5caf-479d-b400-338de4d605a5.png)

---

## Packages

Nudge is updated frequently and the latest version is always available from [Nudge Releases](https://github.com/macadmins/nudge/releases).

Using [Jamf Pro Package Management](https://docs.jamf.com/10.38.0/jamf-pro/documentation/Package_Management.html) as a guide, upload the required Nudge .PKG:
- Nudge_Suite-1.1.10.x.pkg

---

## Smart Group

Using the Jamf Pro Administrator's Guide [Smart Groups](https://docs.jamf.com/10.38.0/jamf-pro/documentation/Smart_Groups.html) as a guide, create the following Smart Groups:

### Update Smart: Nudge

| And / Or | | Criteria | Operator | Value | |
|----------|-|----------|----------|-------|-|
| | ( | Application Title | is | `Nudge.app` | |
| and | | Application Version | is not | `1.1.10.81462` | ) |
| or | | Application Title | does not have | `Nudge.app` | |
| and | | Operating System Version | greater than or equal | `11.0.1` | |

<img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Update%20Smart%20Nudge.png" width="900">

---

## Configuration Profile
### Using the Jamf Pro JSON Schema to deploy a Configuration Profile for Nudge

#### Resources
- [Managing Settings for Computer Applications using JSON Schema and Jamf Pro](https://docs.jamf.com/technical-papers/jamf-pro/json-schema/10.26.0/Introduction.html)
- [Jamf Pro JSON Schema for Nudge v1.1.0](https://rumble.com/vmr44w-jamf-pro-json-schema-for-nudge-v1.1.0.html) (1:34; no audio)

#### Procedure
1. Log in to Jamf Pro
1. Click **Computers** at the top of the page
1. Click **Configuration Profiles**
1. Click **New** <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Icon_New_Button.png" height="18">
1. Use the **General** payload to configure basic settings, including:
	- **Name:** `Nudge`
	- **Description:** `Configures Nudge to company standards`
	- **Site:** (Select an appropriate [Site](https://docs.jamf.com/10.38.0/jamf-pro/documentation/Sites.html))
	- **Category:** (Select an appropriate [Category](https://docs.jamf.com/10.38.0/jamf-pro/documentation/Categories.html))
	- **Level:** `Computer Level`
	- **Distribution Method:** `Install Automatically`
1. Use the **Applications & Custom Settings** payload and select **External Applications**
1. Click **Add** in the upper right corner
1. Choose **Custom Schema** as Source, then enter `com.github.macadmins.Nudge` as Preference Domain
1. Click **Add Schema** and paste in the entire contents of [Jamf Pro JSON Schema for Nudge](https://github.com/macadmins/nudge/blob/main/Schema/jamf/com.github.macadmins.Nudge.json)
1. Click **Save** to display a list of configurable settings
1. Add values to the managed keys to customize the app settings
	- You can view the plist of keys and values by clicking the **Plist preview** button
	- See [Nudge Preferences](https://github.com/macadmins/nudge/wiki/Preferences) for detailed information
1. Click the **Scope** tab and configure the scope of the profile
1. Click **Save**

When you save the settings, Jamf Pro automatically distributes the configured properties to the target computers.

#### Over-configuring Nudge

[_Some_ Mac Admins](https://github.com/dan-snelson) tend to over-configure Nudge. The following examples are designed to show a bare-minimum configuration; if this meets your needs, you're done.

Note how only two settings — `requiredInstallationDate` and `requiredMinimumOSVersion` — are required to prompt users to update.

##### Deadline in the past / Greater than released OS

| <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Nudge_Wiki/nudge_minimum_configuration_past_deadline.png" width="900"> |
|:--:|
| **Nudge**: Deadline in the past / Greater than released OS |

<details>
<p>

#### Plist
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>osVersionRequirements</key>
    <array>
      <dict>
        <key>requiredInstallationDate</key>
        <string>2021-09-15T00:00:00Z</string>
        <key>requiredMinimumOSVersion</key>
        <string>12.99</string>
      </dict>
    </array>
  </dict>
</plist>
```

#### Jamf Pro

| <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Nudge_Wiki/jamf_pro_form_editor_minimum_configuration_after_deadline.png" width="900"> |
|:--:|
| **Jamf Pro Form Editor**: Deadline in the past / Greater than released OS |

| <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Nudge_Wiki/jamf_pro_plist_preview_minimum_configuration_after_deadline.png" width="900"> |
|:--:|
| **Jamf Pro Plist Preview**: Deadline in the past / Greater than released OS |

</p>
</details>

<hr width="900" />

##### Deadline in the future / Greater than released OS

| <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Nudge_Wiki/nudge_minimum_configuration_before_deadline.png" width="900"> |
|:--:|
| **Nudge**: Deadline in the future / Greater than released OS |

<details>
<p>

#### Plist
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>osVersionRequirements</key>
    <array>
      <dict>
        <key>requiredInstallationDate</key>
        <string>2022-05-26T00:00:00Z</string>
        <key>requiredMinimumOSVersion</key>
        <string>12.99</string>
      </dict>
    </array>
  </dict>
</plist>
```

#### Jamf Pro

| <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Nudge_Wiki/jamf_pro_form_editor_minimum_configuration_before_deadline.png" width="900"> |
|:--:|
| **Jamf Pro Form Editor**: Deadline in the future / Greater than released OS |

| <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Nudge_Wiki/jamf_pro_plist_preview_minimum_configuration_before_deadline.png" width="900"> |
|:--:|
| **Jamf Pro Plist Preview**: Deadline in the future / Greater than released OS |

</p>
</details>


---

## Policy

Using the Jamf Pro Administrator's Guide [Policies](https://docs.jamf.com/10.35.0/jamf-pro/documentation/About_Policies.html) as a guide, add the following policy to Jamf Pro:

![Screen Shot 2022-06-05 at 12 04 03 PM](https://user-images.githubusercontent.com/24623109/172064268-a3d6377b-b62e-45f4-b7f0-afb2d606ecf9.png)

### Nudge Suite (1.1.10.x)
#### Options
- **General**
	- Display Name: Nudge Suite (1.1.10.x)
	- Trigger: Recurring Check-in
	- Execution Frequency: Ongoing
- **Package**
	- Nudge_Suite-1.1.10.x.pkg
- **Maintenance**
	- Update Inventory 

#### Scope
- **Targets:** Update Smart: Nudge
- **Limitations:** No Limitations
- **Exclusions:** No Exclusions

---

## Patch Management Software Title

Jamf now offers a [Patch Management Software Title](https://docs.jamf.com/10.38.0/jamf-pro/documentation/Patch_Management_Software_Titles.html#ID-00021990) for Nudge. 

---

## General Resources

- [Feature Requests & Technical Issues](https://github.com/macadmins/nudge/issues)
- [MacAdmin's Slack #nudge-jamf](https://slack.com/app_redirect?channel=C02KPHZ7MDX)
- [Creating Launch Daemons and Agents](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/CreatingLaunchdJobs.html)
  - [Timed Jobs Using launchd](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/ScheduledJobs.html#//apple_ref/doc/uid/10000172i-CH1-SW1)
- [Nudge – Tips for Testing](https://bigmacadmin.wordpress.com/2022/12/08/nudge-tips-for-testing/)

### Reference Images

- [Examples of the User Interface](https://github.com/macadmins/nudge/blob/main/README.md#examples-of-the-user-interface)
- [User Interface Field Names](https://github.com/dan-snelson/Nudge-Post-install/wiki/8.-General-Resources#reference-images)

### Reference Configuration Profiles

#### Single Language (Thanks, [@emily](https://github.com/smashism).)
<details>
<p>

```XML
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>PayloadContent</key>
	<array>
		<dict>
			<key>PayloadContent</key>
			<dict>
				<key>com.github.macadmins.Nudge</key>
				<dict>
					<key>Forced</key>
					<array>
						<dict>
							<key>mcx_preference_settings</key>
							<dict>
								<key>optionalFeatures</key>
								<dict>
									<key>acceptableApplicationBundleIDs</key>
									<array>
										<string>us.zoom.xos</string>
										<string>com.apple.iWork.Keynote</string>
										<string>com.apple.Keynote</string>
										<string>com.microsoft.Powerpoint</string>
										<string>com.cisco.webexmeetingsapp</string>
										<string>com.webex.meetingmanager</string>
										<string>Cisco-Systems.Spark</string>
									</array>
									<key>aggressiveUserExperience</key>
									<true/>
									<key>attemptToFetchMajorUpgrade</key>
									<true/>
									<key>enforceMinorUpdates</key>
									<true/>
								</dict>
								<key>osVersionRequirements</key>
								<array>
									<dict>
										<key>aboutUpdateURL</key>
										<string>https://support.apple.com/HT212872</string>
										<key>requiredInstallationDate</key>
										<string>2021-10-29T17:00:00Z</string>
										<key>requiredMinimumOSVersion</key>
										<string>11.6.1</string>
										<key>targetedOSVersionsRule</key>
										<string>11</string>
									</dict>
									<dict>
										<key>aboutUpdateURL</key>
										<string>https://support.apple.com/HT212869</string>
										<key>requiredInstallationDate</key>
										<string>2021-10-29T17:00:00Z</string>
										<key>requiredMinimumOSVersion</key>
										<string>12.0.1</string>
										<key>targetedOSVersionsRule</key>
										<string>12</string>
									</dict>
								</array>
								<key>userExperience</key>
								<dict/>
								<key>userInterface</key>
								<dict>
									<key>iconDarkPath</key>
									<string>/path/to/image.png</string>
									<key>iconLightPath</key>
									<string>/path/to/other-image.png</string>
									<key>showDeferralCount</key>
									<true/>
									<key>singleQuitButton</key>
									<true/>
									<key>updateElements</key>
									<array>
										<dict>
											<key>_language</key>
											<string>en</string>
											<key>mainContentText</key>
											<string>Hey there! \n\nWe noticed this Mac has available software updates. Keeping macOS up-to-date is an important part in keeping devices and data secure.\n\nPlease update this Mac by clicking the Update Device button to install the available updates.</string>
											<key>mainHeader</key>
											<string>This Mac requires a security update</string>
											<key>subHeader</key>
											<string>A friendly reminder from IT ❤️</string>
										</dict>
									</array>
								</dict>
							</dict>
						</dict>
					</array>
				</dict>
			</dict>
			<key>PayloadDisplayName</key>
			<string>Custom Settings</string>
			<key>PayloadIdentifier</key>
			<string> </string>
			<key>PayloadOrganization</key>
			<string> </string>
			<key>PayloadType</key>
			<string> </string>
			<key>PayloadUUID</key>
			<string> </string>
			<key>PayloadVersion</key>
			<integer>1</integer>
		</dict>
	</array>
	<key>PayloadDescription</key>
	<string></string>
	<key>PayloadDisplayName</key>
	<string>Nudge OS Update Settings</string>
	<key>PayloadEnabled</key>
	<true/>
	<key>PayloadIdentifier</key>
	<string> </string>
	<key>PayloadOrganization</key>
	<string> </string>
	<key>PayloadRemovalDisallowed</key>
	<true/>
	<key>PayloadScope</key>
	<string>System</string>
	<key>PayloadType</key>
	<string>Configuration</string>
	<key>PayloadUUID</key>
	<string> </string>
	<key>PayloadVersion</key>
	<integer>1</integer>
</dict>
</plist>
```

</p>
</details>

#### Two Languages (Thanks, [@colorenz](https://github.com/colorenz).)
<details>
<p>

```XML
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>optionalFeatures</key>
    <dict>
      <key>aggressiveUserExperience</key>
      <false/>
      <key>asyncronousSoftwareUpdate</key>
      <false/>
      <key>attemptToFetchMajorUpgrade</key>
      <false/>
      <key>enforceMinorUpdates</key>
      <true/>
    </dict>
    <key>osVersionRequirements</key>
    <array>
      <dict>
        <key>aboutUpdateURL</key>
        <string>https://excample.com</string>
        <key>requiredInstallationDate</key>
        <string>2021-11-10T00:00:00Z</string>
        <key>requiredMinimumOSVersion</key>
        <string>11.6.1</string>
        <key>targetedOSVersions</key>
        <array/>
        <key>targetedOSVersionsRule</key>
        <string>default</string>
      </dict>
    </array>
    <key>userExperience</key>
    <dict>
      <key>allowUserQuitDeferrals</key>
      <true/>
      <key>allowedDeferrals</key>
      <integer>30</integer>
      <key>allowedDeferralsUntilForcedSecondaryQuitButton</key>
      <integer>30</integer>
      <key>approachingRefreshCycle</key>
      <integer>3600</integer>
      <key>elapsedRefreshCycle</key>
      <integer>3600</integer>
      <key>imminentRefreshCycle</key>
      <integer>3600</integer>
      <key>imminentWindowTime</key>
      <integer>24</integer>
      <key>initialRefreshCycle</key>
      <integer>18000</integer>
      <key>maxRandomDelayInSeconds</key>
      <integer>3600</integer>
      <key>noTimers</key>
      <false/>
      <key>randomDelay</key>
      <true/>
    </dict>
    <key>userInterface</key>
    <dict>
      <key>fallbackLanguage</key>
      <string/>
      <key>forceFallbackLanguage</key>
      <false/>
      <key>forceScreenShotIcon</key>
      <false/>
      <key>iconDarkPath</key>
      <string>/Users/Shared/example.png</string>
      <key>iconLightPath</key>
      <string>/Users/Shared/example.png</string>
      <key>showDeferralCount</key>
      <true/>
      <key>simpleMode</key>
      <false/>
      <key>singleQuitButton</key>
      <true/>
      <key>updateElements</key>
      <array>
        <dict>
          <key>_language</key>
          <string>de</string>
          <key>actionButtonText</key>
          <string>Gerät aktualisieren</string>
          <key>customDeferralButtonText</key>
          <string>Zeitpunkt wählen</string>
          <key>informationButtonText</key>
          <string>Mehr Informationen</string>
          <key>oneDayDeferralButtonText</key>
          <string>Ein Tag</string>
          <key>oneHourDeferralButtonText</key>
          <string>Eine Stunde</string>
          <key>mainContentHeader</key>
          <string>Dein Gerät wird während dieses Updates neu gestartet</string>
          <key>mainContentNote</key>
          <string>Wichtiger Hinweis</string>
          <key>mainContentSubHeader</key>
          <string>Aktualisierungen können ca. 30 Minuten dauern.</string>
          <key>mainContentText</key>
          <string>Um das Update zu starten, klicke auf die Schaltfläche Gerät aktualisieren und befolge die angegebenen Schritte.\n\nEs kann notwendig sein, dass das Gerät nach Installation des Updates noch einmal neugestartet werden muss.\n\nBitte lies dir vorher weitere Informationen zur Update Installation unter Mehr Informationen durch.</string>
          <key>mainHeader</key>
          <string>Dein Gerät benötigt Sicherheitsupdates</string>
          <key>primaryQuitButtonText</key>
          <string>Später aktualisieren</string>
          <key>secondaryQuitButtonText</key>
          <string>Verstanden</string>
          <key>subHeader</key>
          <string/>
        </dict>
        <dict>
          <key>_language</key>
          <string>en</string>
          <key>actionButtonText</key>
          <string>Update Device</string>
          <key>customDeferralButtonText</key>
          <string>Custom reminder</string>
          <key>informationButtonText</key>
          <string>More Info</string>
          <key>oneDayDeferralButtonText</key>
          <string>One Day</string>
          <key>oneHourDeferralButtonText</key>
          <string>One Hour</string>
          <key>mainContentHeader</key>
          <string>Your device will restart during this update</string>
          <key>mainContentNote</key>
          <string>Important Notes</string>
          <key>mainContentSubHeader</key>
          <string>Updates can take around 30 minutes to complete</string>
          <key>mainContentText</key>
          <string>To start the update, click the Update Device button and follow the steps shown.\nIt may be necessary to restart the device after installing the update.</string>
          <key>mainHeader</key>
          <string>Moin! Your device needs security updates</string>
          <key>primaryQuitButtonText</key>
          <string>Later</string>
          <key>secondaryQuitButtonText</key>
          <string>I understand</string>
          <key>subHeader</key>
          <string/>
        </dict>
      </array>
    </dict>
  </dict>
</plist>
```

</p>
</details>