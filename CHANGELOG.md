# Page Module

## v13.0.3 (2026-12-30)
 * [BUG] the page form works on a site without a frontend theme: it offers no templates instead of failing

## v13.0.2 (2026-12-30)
 * [BUG] typo in the Czech label of the permission to create pages

## v13.0.1 (2026-12-30)
 * [BUG] Czech messages and labels that were still in English

## v13.0 (2026-12-06)
 * JabiruCMS 13: Laravel 13 and PHP 8.5
 * [BUG] a migration failed on a fresh install

## v9.0 (2023-08-22)
 * JabiruCMS on Laravel 9
 * pages have a hierarchy and can be sorted

## AsgardCMS, not released
 * [ADDED] Laravel 5.6 compatibility

## v3.6.0
 * [ADDED] Add canonical and metadata for pages
 * [CHANGED] Don't show draft pages
 * [CHANGED] Throw a 404 if page status is disabled
 * [CHANGED] Fixed a bug that checked the last radio even if wasn't the right one

## v3.5.2
 * [CHANGED] Adding support for UTF-8 slug for non ASCII characters (Chinese etc.)

## v3.4.0
 * [CHANGED] Fixed vuejs compatibility
 * [CHANGED] Using new <code>remember</code> method in the <code>CachePageDecorator</code> class
 * [CHANGED] Fixing bug where the current page was not cached as well on the server side pagination

## v3.2.0
 * [ADDED] Adding the page status field
 * [CHANGED] Sending the page id from the route parameters to the single media component (makes loading single media faster)
 * [CHANGED] Making the <code>status</code> column in <code>page_translations</code> table nullable (migrate with <code>php artisan module:migrate page</code>)

## v3.1.0
 * [ADDED] New UI interaction on the page index to select pages and mark one or mutiple as on/offline
 * [ADDED] New view page button on edit page views
 * [CHANGED] Sending the full page entity to the PageWasUpdated event
 * [CHANGED] Sending the full page enity to PageWasCreated event
 * [CHANGED] Allow editor component to be dynamic again

## v3.0.3
 * [CHANGED] Set the active tab to the currently active tab

## v3.0.2
 * [CHANGED] Fixing create page key on page index

## v3.0.0
 * [ADDED] Created a vue component for the page table index
 * [ADDED] Create a vue component for the page create and edit views
 * [CHANGED] The page menu item weight has been changed to <code>10</code>.

## v2.5.1
 * [CHANGED] Renamed hook <code>ContentIsRendering</code> to <code>PageContentIsRendering</code> making it more specific

## v2.5.0
 * [ADDED] Trigger event before a page is created (<code>PageIsCreating</code>) allow data to be changed
 * [ADDED] Trigger event before a page is updated (<code>PageIsUpdating</code>) allow data to be changed
 * [CHANGED] Requiring the editor assets via hook
 * [CHANGED] Making editor textarea dynamic
 * [CHANGED] Using the new <code>@editor</code> blade directive for the body textarea field
 * [CHANGED] Remove the ckeditor inclusion on create/edit view stubs
 * [CHANGED] Using the @push js stacks over the scripts section
 * [CHANGED] Using the @push css stacks over the styles section
 * [CHANGED] Sidebar is now loaded via the <code>BuildingSidebar</code> hook

## v2.2.0
 * [ADDED] Testing event trigger on page deletion
 * [ADDED] Testing that the page events are triggered
 * [REMOVED] Removing the page counter as it doesn't serve any purpose besides costing a query

## v2.0.0
 * [ADDED] Laravel 5.4 compatibility
 * [ADDED] Tags, pages can now own tags.
 * [CHANGED] Using new more flexible way of handle permissions via middleware
 * [REMOVED] Removing laracasts/flash dependency
