# Gulp
## How to write code to keep `gulp build` task
### JavaScript
* All initialization should be put into `/public/app.js` file.
* All the rest should be put under `/public/components/**/*.js` files. Such files will be picked up automatically
* Only ignored files are `/public/components/**/*Spec.js`. If more files with different filename patterns should be ignored, the pattern should be added to the `scripts` task.

### Vendor JavaScript
* Vendor files to be merged are listed one-by-one in the `vendor-scripts` task. New files should be added there manually.
* It's preferred to use already minified files and only concatenate them.

### Styles
* All `.scss` files under `/public/components` are picked up by gulp automatically.
* Vendor `.scss` files are included in the `/public/components/_global/base.scss`

### Templates
* (temporary solution) templates are copied one-by-one to the same file structure
* (planned) templates should be concatenated and added to the `app.min.js` file using `templateCache`