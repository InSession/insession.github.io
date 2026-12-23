# insession.github.io

Jordan Marx's website: https://insession.github.io/

GitHub rebuilds the site by itself a minute or two after every commit to `main`. Everything below can be done on github.com with the pencil button.

| To do this | Edit this |
| --- | --- |
| Add an update | `_data/updates.yml`: copy a block to the top and change it. It appears on the home page, the updates page, the project's page and the feed. |
| Change a project | Its file in `_projects/` |
| Add a project | Copy a file in `_projects/`, give it the next `order`, and put its pictures in `assets/img/`. The home page grid is laid out for four, so a fifth needs a small change in `assets/css/site.css`. |
| Change the LinkedIn link or the other social links | `linkedin` and `social` in `_config.yml` |
| Turn on the sign-up box | `signup_key` in `_config.yml`, with an access key from web3forms.com. The key is meant to be public. |
| Change the introduction or About | `index.html` |

Review counts in About are dated November 2026: update the numbers and the date together.

## Preview on a computer

```bash
gem install jekyll:3.10.0 kramdown-parser-gfm webrick
```

```bash
jekyll serve --config _config.yml,_config.preview.yml
```

The preview settings show the LinkedIn link and the sign-up box with stand-in values.

Fonts: Newsreader and Hanken Grotesk, under the SIL Open Font License (`assets/fonts/`).
