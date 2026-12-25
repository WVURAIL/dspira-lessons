# DSPIRA Lessons

This is a website that provides instructions for designing and using a horn telescope through the Digital Signal Processing in Radio Astronomy (DSPIRA) project. Visit it at https://wvurail.org/dspira-lessons/

## Local Development

Follow these steps to work on the website and view a preview locally.

Clone the repository:

```sh
git clone https://github.com/WVURAIL/dspira-lessons
cd dspira-lessons
```

Install Ruby 3.0 or newer, its headers, Bundler and a compiler. On Debian and Ubuntu:

```sh
sudo apt install ruby-dev bundler build-essential libssl-dev zlib1g-dev
```

Configure a virtual environment:

```sh
bundler config set --local path 'vendor'
```

Install dependencies and serve:

```sh
bundle install
bundle exec jekyll serve # pass --watch for live reloads
```

The web server will run at http://localhost:4000

## Adding a New Post

[New Post](https://wvurail.org/dspira-lessons/newpost/)
