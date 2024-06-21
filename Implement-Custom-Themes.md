# Theme

Guide for applying custom theme (custom color) with Angular Material (M3).

Requirements: Angular 17+

## 1. Generate your theme

Run `ng generate @angular/material:m3-theme` command as follows.
You will then be asked to enter the color you want to use as the representive.

```
$ npm run ng generate @angular/material:m3-theme

? What HEX color should be used to generate the M3 theme? It will represent your primary color palette. (ex. #ffffff) #
```
NOTE: There are other questions, but I will omit them because they are optional. You can leave them blank.

Then, `client/m3-theme.scss` has been generated. Move it to `client/src/m3-theme.scss`.
```
$ mv client/m3-theme.scss client/src/
```

## 2. Remove prebuilt theme
Open `client/angular.json` in your editor.

Then, remove `"../node_modules/@angular/material/prebuilt-themes/azure-blue.css"` from the following arrays.

- `projects` -> `client` -> `architect` -> `build` -> `options` -> `styles` array.
- `projects` -> `client` -> `architect` -> `test` -> `options` -> `styles` array.

Now, you will probably end up with only "src/styles.scss" remaining in the above arrays.

## 3. Apply your theme

Open `client/src/m3-theme.scss` in your editor, and look at the end of the file.

You will find your theme name there.
For example, in following case `$light-theme` is your theme name.
```scss
$light-theme: mat.define-theme(
  (
    color: (
      theme-type: light,
      primary: $_primary,
      tertiary: $_tertiary,
    ),
  )
);
```

Then, add the following code to the TOP of `client/src/styles.scss`, which imports the your theme.
```scss
@use '@angular/material' as mat;
@use './m3-theme.scss';
@include mat.core();

html {
  @include mat.all-component-themes(m3-theme.$light-theme);
}

/* below is the original code of styles.scss */
```
NOTE: if your theme's name is different from `$light-theme`, replace it with your theme's name (such as `$dark-theme`).

## Appendix

See also https://material.angular.io/guide/theming#custom-theme
