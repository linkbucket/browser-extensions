# Changelog

All notable changes to the Linkbucket browser extension are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

- Pages Linkbucket can't save (browser pages such as new tab or settings, and http:// pages) say why instead of showing an empty page card and a Save that always fails
- Bump tom-select to 2.7.0

## [0.5.2]

- Close the tag suggestions after a tag is picked (click, Enter or Tab); typing reopens the list

## [0.5.1]

- Fix the popup blinking on open: the window now opens at its last rendered height instead of a header-only strip that snaps to full size

## [0.5.0]

- Save links into folders with per-folder tags (placement cards); reopening a saved link shows and edits its existing placements
- My Links is optional: a checkbox on its card enables folder-only saves
- Show the page title with the URL beneath it instead of a raw URL field
- Tag suggestions open downward and size themselves to the room below the field
- The folder picker is the same searchable Tom Select control as the tag fields
- An already-saved link opens with a green check and "Saved N days ago", and its button reads "Save changes"
- Deselecting every place on a saved link turns the button into "Move to trash"
- Compact restyle following the design explorations: smaller fields and spacing, and a bucket mark + wordmark header replacing the large illustration

## [0.4.2]

- Replace webextension-polyfill with a native chrome/browser shim (smaller bundle)
- Add explicit Manifest V3 content security policy
- Bump tom-select to 2.6.0

## [0.4.1]

- Update tag search endpoint from `/user_tags` to `/tags`

## [0.4.0]

- Restyle Tom Select tags to match web app; switch to dropup dropdown; fix autofocus and cursor sizing

## [0.3.0]

- Add Firefox support; cross-browser build system; auto-persist key fields during setup

## [0.2.5]

- Enforce HTTPS-only URLs and disable URL field editing

## [0.2.4]

- Improve tag input styling and typing performance

## [0.2.3]

- Align tag input behavior with main Linkbucket app

## [0.2.2]

- Support adding existing bookmarks

## [0.2.1]

- Switch tag loading to remote search-based fetching

## [0.2.0]

- Add tag support

## [0.1.0]

- Initial release
