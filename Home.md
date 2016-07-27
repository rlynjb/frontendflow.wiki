Welcome to the gravtheme-frontendflow wiki!

This are documented notes on both Design and Development that is tied up with Front-End Development.

-----

# Design Aspect

- Mobile First approach
- When working with Designers, **ask for data on Grid system**
  * Designers use Adobe Reflow or Invisionapp's Macaw
  * Data to consider:
    * Gutter width
    * Number of Columns
    * Max width of container
  * Consult Zurb Foundation's `settings.scss` file
- Consider **General Typography** stylesheet
  * Consult Zurb Foundation's `settings.scss` file
- Consider **General Color palette** stylesheet
  * Consult Zurb Foundation's `settings.scss` file

## Quick prototyping Method

1. Layout Structure
2. Skin layout
3. Tighten up Typography
4. Tighten up Boxes, Grid, Columns, Rows, Gutter

-----

# Development Aspect

To give a gist of what this theme consist.

- Grav Theme templating
  * Consult http://getgrav.org for Theming documentation
  * Determine if going to be a Modular, Child, Standard page template
  * Use Blueprints form for static contents to be editable on Admin
- Sass
- Plain Javascript with jQuery
- Gulp.js for CSS and JS build
- Bower for dependency plugins
- NPM to install Bower and Gulp modules

## Things to consider in Development:

- File size of built CSS and JS files
- File size of images
- Number of HTTP requests
- Order of files loaded on index or base html file
