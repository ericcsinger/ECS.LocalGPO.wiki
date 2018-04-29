# User Right Assignments:
In order to modify the local user right assignments, I needed to write a Powershell code wrapped around secedit.exe.  The way to work with secedit is pretty straightforward.  You utilize secedit to export a config file.  That config file is really just a text file with a list of user rights in a non-friendly name, and a list of SIDs, that are comma separated.  Essentially, these functions work by exporting the current secedit config to the temp directory.  Depending on which function is being executed, it will either simply parse the contents to provide you a friendly view of the data, or it will add / remove if you're running those specific commands.

## Get-ECSLocalGPOUserRightAssignment:
This function can be used to audit or export the current state of your local GPO user right assignments.  The export will be an object in a table format, rather than a more complex nested object.  I did this to make exports easier.  

### Properties of this command:

**SIDWithOutTheAsterix:**
Secedit, always stores the SID with a preceding astrix "*".  This property simply contains the SID without the astrix.  I figure if you need the SID, it's a little less data massaging you'll need to do.

**SIDWITHTheAsterix:**
As I mentioned above, the sid by default is stored in secedit with an asterix.  This is simply to capture that raw data in an object.

**SecEditUserRightName:**
This is the secedit right name.  Meaning, if you were to open that secedit config file, this is the real name you would see and not the friendly user right name.  You can find the real secedit user right name, but Googling the friendly user right.

**UserRightDescription:**
While I realize most probably won't be doing their analysis in Powershell, I wanted to list the description of the user right assignment.  I pulled this from Microsoft, so it's not my content.

**FriendlyUserRightName:**
This is what you see the user right called when you open up the GUI.  For example "perform volume maintenance"

**FriendlySIDName:**
I plan to change this to "identity" soon, but will keep the alias around for backwards compatibility.  That said, this is the friendly account name.  Whether it's a user or group.  If I couldn't find a name mapping, this will contain some text letting you know it may be an orphaned object.  Finally, this will identify both local objects as well ad domain object.

### Parameters of this function:

**MergePolicy: (Optional)**
This tells secedit to export using the mergepolicy parameter.  Microsoft defines it as 
>Merges and exports domain and local policy security settings.

Not exactly the most descriptive.  I've found that it seems to filter out local GPO settings and instead only exports GPO managed settings.  I wanted to include it though, incase someone else needed the functionality.

**Verbose (Optional):**
If for some reason you want to troubleshoot what's going on.  I tried to provide very verbose output of what my function is doing as it's doing it.  It's probably a little tough to read, so feedback is always welcome.

### How to execute / examples:

Really easy, these are two examples, one without mergedpolicy and one with.

**Non-MergedPolicy:**

`Get-ECSLocalGPOUserRightAssignment`

**MergedPolicy:**

`Get-ECSLocalGPOUserRightAssignment -MergedPolicy`

The output looks like this:
![](https://github.com/ericcsinger/ECS.LocalGPO/blob/master/Wiki%20Items/Pictures/Get-ECSLocalGPOUserRightAssignment%20results.png)

