# rails_starter_kit

**English** · [Türkçe](README.tr.md)

A small task manager generated with Rails 4.1 scaffolding, built in March 2015 while I was learning Ruby on Rails.

> **Status:** Archived. Learning project from 2015, kept for reference; no longer maintained.

Despite the name, this is not a reusable starter kit: it is a `rails new` app with a single
scaffolded resource, `Task`. The original README called it "Görev Yöneticisi Uygulaması" (task
manager app). The field names are Turkish: `gorev` (task), `aciklama` (description) and
`tamamlandi` (done).

## Features
- Create, list, show, edit and delete tasks at `/tasks`, as HTML and as JSON (Jbuilder)
- Validations: the task must be 5–255 characters long, the description at least 10 characters
- The generated controller tests (not updated after the validations were added)

## Tech stack
- Ruby on Rails 4.1.8, SQLite3
- jQuery, Turbolinks, Jbuilder, Sass
- `coffee-script-source` pinned to 1.8.0 (the usual workaround for an ExecJS error on Windows at the time)

## Running locally
```bash
bundle install
bin/rake db:migrate
bin/rails server
```

Then open http://localhost:3000/tasks (there is no root route).

> Written for Rails 4.1 on Windows in 2015 (the `Gemfile.lock` platform is `x86-mingw32`); it will
> likely need updates to run on current versions.

## Related projects
- [rails-on-form](https://github.com/furkancelik/rails-on-form) — the sign-up and login app I wrote the following week
- [HizliRuby](https://github.com/furkancelik/HizliRuby) — the Turkish Ruby notes I was writing the same week
