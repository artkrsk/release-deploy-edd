# Changelog

## 1.1.6 – December 30, 2026

* improved: the script for the settings and file status is less than half the size.
* fixed: the file status left out parts of some error messages that contained HTML.

## 1.1.5 – November 22, 2026

* added: the PHP error log says why a download from GitHub failed.
* improved: requests to GitHub give up after 10 seconds instead of 30.
* improved: confirmed compatibility with WordPress 7.2.
* fixed: customers saw a server error, not a notice to try again, when GitHub failed.
* fixed: updates through EDD Software Licensing failed for files hosted on GitHub.

## 1.1.4 – November 18, 2026

* improved: the GitHub file browser says why the releases of a repository did not load.
* improved: the file status no longer blames a missing release for an invalid token.
* fixed: browsers could keep an old copy of the GitHub file browser after an update.
* fixed: edd_release_deploy_asset_file returns an empty string for files over max_bytes.

## 1.1.3 – November 9, 2026

* fixed: EDD Software Licensing updates from GitHub failed on LiteSpeed 1.9 and newer.

## 1.1.2 – November 7, 2026

* fixed: updates from GitHub failed with no update file selected in Software Licensing.
* fixed: the file status showed Ready even when GitHub would not serve the file.
* fixed: a valid new token was shown with a limit of only 60 GitHub API calls per hour.

## 1.1.1 – September 21, 2026

* fixed: the plugin's settings and the file status lost their colors in version 1.1.0.

## 1.1.0 – September 15, 2026

* added: edd_release_deploy_asset_file filter to get a local copy of a release file.
* improved: now requires PHP 8.0 or newer.
* fixed: Release Deploy and Release Deploy Pro could both run at the same time.
* fixed: GitHub tokens longer than 255 characters were cut off in the settings.
* security: any logged-in user could send requests to the GitHub file browser.
* security: the GitHub file browser is now limited to users who can edit downloads.
* security: the GitHub file browser no longer listens to logged-out visitors.
* security: the GitHub file browser takes download links only from api.github.com.

## 1.0.4 – August 13, 2026

* improved: confirmed compatibility with WordPress 7.1.

## 1.0.3 – June 29, 2026

* added: a refresh button for the files of a release in the GitHub file browser.
* fixed: the GitHub file browser did not open in the download editor.

## 1.0.2 – May 21, 2026

* improved: confirmed compatibility with WordPress 7.0.

## 1.0.1 – December 1, 2025

* improved: confirmed compatibility with WordPress 6.9.

## 1.0.0 – November 8, 2025

* Initial public release.
