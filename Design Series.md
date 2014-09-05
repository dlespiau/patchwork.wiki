## Series

* One of more patches
* Series can be introduced by a cover-letter mail (optional)
* patches are sent as replies to the first mail (which is either the cover-letter or the first patch). The reply can either be a direct reply or a reply to the previous mail. In any case every patch in a series share the same  "root" message. 

## Schema

	- id
	- name/title (subject of the cover letter, or first patch title if no cover letter)
        - version (one integer)
	- number of patches
	- root_msgid (see comment and usage in current code)
	- cover_letter (optional, the description of the series that can be sent at the same time on the mailing as the root message)
	- submitter
	- submission date (first time the series appears)
	- last update date (the last time the series has had some activity (a patch updated, a patch reviewed, ...)
	- state (this needs to be better defined, it should be a "summary" of the states of the patches)