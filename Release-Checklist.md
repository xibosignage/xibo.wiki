Each new release should have followed this check list before final release:

* Increment DB Version in data.sql, *version_number*.sql and include.php (**cms**)
* Increment XMDS Schema Version if appropriate (**cms**)
* Increment Version Number in config file (**manual**)
* Prepare the Release Notes (**manual**)
* Increment Version Number in Xibo for Windows ApplicationSettings.cs (**dotnetclient**)
* Merge all changes into Release Branch
* Update all Milestone tagged bugs as "Fix Released"
* Pull Translations and upload to repository
* Tag release in Xibo CMS Repository
* Build Xibo for Windows MSI
* Publish Release Files (for download and Cloud)
* Pull the Manual to xibo.org.uk/manual/
* Blog Post on xibo.org.uk
* Social Media Posts
