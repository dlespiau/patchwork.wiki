A dumping ground for now, needs some organisation.

* Series
  - test when the root message of a series comes after subsequent patches
  - Multiple patches without cover letter
  - Multiple patches with cover letter
  - Series view on the UI side
  - Series command in pwclient
  - Way to know when a series has been fully posted (including all patches) to
    be handed over some testing infrastructure (that could be a simple script)
  - series as a foreign key of Patches
  - remove Bundles
* ml -> patchwork communication
  - If someone answers a patch with a r-b tag -> mark patch as reviewed
  - If someone answers patch 0/ -> mark patches as reviewed.
  - auto-supersede according to patch subject and in-line revision
  - auto-bundling for threads, even for follow-up patches in-reply-to the
    same thread.
  - Ensure patches that have been merged get marked as such automatically.
    OpenEmbedded is using the pre-push hooks that are supposed to do this, but
    if the patch has changed even slightly during merging, the hook script won't
    find it and it has to be manually marked.

    Carl/Richard suggesting matching the subject. We could also add some fuzz
    on the subject matching in case a typo has been fixed when applying (Say
    using the Levenshtein distance)

    Need example patches to characterize the failure cases and see what we can
    do.
  - Prevent the merge of a patch not marked as reviewed?
  - "drm/i915: Gen2/3 C3 wakeup stuff" -> rb on cover letter -> series rb
  - r-b in the commit when sending the patch -> patch rb
  - have a way to discard a series by answering the root mail of a series
  - Make sure patches sent from a separate person than the patch author is
    correctly attributed (From: in the body of the message)
* patchwork -> ml communication
  - If a patch/series is reviewed, send Reviewed-by tag to ml
  - Allow reviewing in the browser and send a mail with the comments
  - When the patch is merged, send a notification on the ml
* patchwork
  - Store r-b/ack-b tags in the db so we can get an "augmented" patch out of
    patchwork, eg. patch is posted on the ml, someone answers with a r-b -> we
    can get
  - Full visual overhaul
  - Full usabiliy ovherhaul (user testing?)
  - A way to visualize people review load (number of patches pending, number of
    patches reviewed the last n weeks/last month)
  - Separate the commit message for the "Comment" table? they are different and
    atm all comments show up before the unified diff
  - LDAP support for user authentication.
* Review
  - Rename Delegate to Reviewer?
  - A better way to delegate Series to any registered user
  - Assign series with pwclient
  - assignment/due dates for review
  - auto-poke mail to reviewer+author+manger on overdue review (configurable
    number of days)
  - free-form text to track progress -> No? the db can track that instead of a
    free form text area
  - Notification to the maintainers when a series is fully reviewed?
  - Make a diff between versions of a series?
* Bugs
  - filter bug when Person has no name
  - Fix the bug(s) where some patches sent to the mailing list just don't show
    up in patchwork. A common trigger for this seems to be where non-English
    characters are in the submitter's name or patch subject, but it may not be
    the only cause.
* pwclient
  - XML-RPC doesn't have a good way two do server->pwclient communication, for
    instance, we can't really have a pwclient waiting for an event (say "a new
    series appeared on the ML") -> Switch to web sockets? (gevent?)
  - Any features added to patchwork server side be accessible through the
    pwclient and xml-rpc. This allows for powerful scripting. -> Be more
    precise, go through what we want here
  - allow manual bundling through the xml-rpc interface, with support in the
    pwclient cli tool -> I want to remove Bundling in favour of automatic
    Series
* Tag?
  - Mark patches Cc: stages and have a way to track them?
  - Things like "RFC" shouldn't be in the state list and probably not shown by
    default in the list of pending patches needed review

== Done
  - remove signature automatically
