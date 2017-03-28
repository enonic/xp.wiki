For the back-end, there is also this list: https://docs.google.com/spreadsheets/d/1YSaf9m1OHStn_GWISZul8qDFFzXqtJnzriyihWhoe6o/edit#gid=0

## Ideas

* Use PurpleJS as the core JS engine.
* Remove all @Deprecated code.
* Upgrade ES - decide on how to handle the "we dont support embedded ES anymore" - issue
* Include possibility to return source fields both in node and content findX

## Breaking changes

* Fix path case-issues - make sure everything stored is case insensitive
* Move js-library files from `/site/lib` to `/lib`.
* Remove `/site` from require/resolve-search. This means that you will need to specify `/site/..` if the js-file is located there.
* Make findX-content return id instead of full content (plus field)
* Lower-case http-headers in controller requests
* Move `DescriptorKey` to `com.enonic.xp.descriptor`. This will break content-lib.

## Wishes
* Accessibility improvements
* Fix index layout: Version/Branch into separate indexes - needs rewrite of diff-query (changelog?)
* Upgrade process makeover - automatic data upgrade.
* Remove the branch parameter from JS libraries functions? (We now have context)
* Part/layout/page usage stats (is part XXX in use on this site? where?)

