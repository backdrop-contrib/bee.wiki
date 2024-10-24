A bunch of custom scripts and commands that might be useful.

* [Convert embedded media (images and video) from Drupal 7 to Backdrop equivalents](https://gist.github.com/herbdool/eebe5d0b612e07bf81e29cf7a02207f0). Place in web root and run with `bee php-script convert-d7media2backdrop.php`.
* [utf8mb4 converter](https://gist.github.com/herbdool/18f35fb85340c64b55c6c48170129eeb). Place in webroot under `.bee` and run `bee utf8mb4-convert`.
* [Convert field collection to paragraphs](https://gist.github.com/herbdool/556b5246544868f66debcaaa0c2ed5b3). Place in web root and run with `bee php-script convert-fc2p.php`.
* [Convert Location module data to Address, Telephone and Email](https://gist.github.com/herbdool/5887dbdbb8a503b17c52d657f8854a92). Place in web root and run with `bee php-script convert-location.php`.

Follow https://github.com/backdrop-contrib/bee/wiki/Extending-Bee#hook_bee_command to see where best to place custom bee commands.