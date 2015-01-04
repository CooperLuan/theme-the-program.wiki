# How to use jekyll theme

[jekyll-theming](http://jekyllbootstrap.com/usage/jekyll-theming.html)

```sh
# remove existed dir
rm -rf ./_theme_packages/the-program/
rm -rf ./_includes/themes/the-program/
rm -rf ./assets/themes/the-program
# install theme from github
rake theme:install git="https://github.com/CooperLuan/theme-the-program.git"
# switch theme
rake theme:switch name="the-program"
```
