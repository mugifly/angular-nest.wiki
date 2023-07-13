# Troubleshooting

## Client

### `Error: Can't resolve './node_modules/@angular/material/prebuilt-themes/indigo-pink.css' in ...`

Since this project is a monorepo, some files have different locations than the Angular standard.

So you need to fix the path to the css file in your `angular.json`.

`"./node_modules/@angular/material/prebuilt-themes/indigo-pink.css"` <br>
-> `"../node_modules/@angular/material/prebuilt-themes/indigo-pink.css"` 


----

[Home](Home)