Below are steps & notes to deploy HackathonManager on Dokku. This assumes you already have [Dokku](http://dokku.viewdocs.io/dokku/) running on a machine and can SSH into the box. DNS should likely be set up as well, but isn't required for bare minimum functionality.

If you have any questions at all, please don't hesitate to reach out to [Stuart](https://github.com/sman591)! This doc is very much a work in progress but we want to keep it as up to date as possible.

## Dokku plugins

Currently used and required Dokku plugins (other than the defaults):

* [MySQL](https://github.com/dokku/dokku-mysql)
* [Redis](https://github.com/dokku/dokku-redis) (required by Sidekiq)
* [dokku-letsencrypt](https://github.com/dokku/dokku-letsencrypt) (Optional: free, automated SSL certificates)

### Dokku Setup Steps

**We'll be using `hm` as the app name in these steps,** as well as sharing the same `hm` name for both the app, database, and redis name. You're free to use another names.

```bash
dokku apps:create hm
dokku config:set hm MYSQL_DATABASE_SCHEME=mysql2
dokku mysql:create hm
dokku mysql:link hm hm
dokku redis:create hm
dokku redis:link hm hm
dokku checks:disable hm worker
dokku config:set hm \ [environment variables]
```

Where `[environment-variables]` is a list of all environment variables:

```bash
# Dokku-specific environment variables
BUILDPACK_URL=https://github.com/heroku/heroku-buildpack-ruby.git \
DOKKU_DEPLOY_HOOKS_PREFIX=/app \
ENVIRONMENT="production" \

# Generic environment variables
SECRET_KEY_BASE="" \
DEVISE_SECRET_KEY="" \
DEVISE_SECRET_KEY="" \
AWS_BUCKET="" \
AWS_ACCESS_KEY_ID="" \
AWS_SECRET_ACCESS_KEY="" \
AWS_REGION="" \
ROLLBAR_ACCESS_TOKEN="" \
SPARKPOST_API_KEY="" \
```

`SECRET_KEY_BASE` and `DEVISE_SECRET_KEY` (above) must be set to run a deploy. You can generate secrets via `bundle exec rake secret`. This "secret" is a 64-byte hexadecimal string (128 characters). You could also generate this with `head -c 64 /dev/urandom | xxd -ps -c 128` if you are on a standard Linux distribution.

Once all configuration is set, add Dokku as a remote & run an initial deploy.

### Initial deploy

First, we have to disable our `CHECKS`. Since our initial deploy won't have a working database, checks will fail and block deploys.

On the server, run:
```bash
dokku checks:disable hm web
```

Then, do a local deploy to Dokku:
```bash
# Run this on your LOCAL machine, NOT on the server
git clone git git@github.com:codeRIT/hackathon_manager
cd hackathon_manager
git add remote dokku dokku@your-host.example.com:hm
git push dokku master
```

You'll be able to easily see the progress of the build and any errors.

Once this succeeds, return back to the server to re-enable our web checks and seed the now-prepared database.

```bash
dokku checks:enable hm web
dokku run hm bin/rails db:seed
```

### Validating initial deploy

* Deploy should succeed without any red flags in the build log
* Should be able to submit an application on the website & receive an immediate confirmation email

If everything works, verify any configs for Travis (web UI and `.travis.yml`) and do a test deploy via Travis.

## Nginx Config

Usually, there's no need to modify the nginx config for the apps. However, we have a few special cases.

1. Create the directory `/home/dokku/hm/nginx.conf.d/`
2. Add files ending in `.conf` (such as `rewrites.conf`) that you want loaded
3. Restart nginx: `dokku nginx:build-config hm`

### Sidekiq

Sidekiq's web UI will throw a 502 Gateway error out of the box on production. To fix this, [increase the nginx buffer size](https://github.com/mperham/sidekiq/issues/3143#issuecomment-248923576).

Create `proxy_buffer.conf` with the following:

```
# Fix for Sidekiq web console
proxy_buffer_size   128k;
proxy_buffers   4 256k;
proxy_busy_buffers_size   256k;
```

### Resumes

Support decently-sized resumes. 

Create `upload.conf` with the following:

```
client_max_body_size 2M;
```

### Gallery

To do things like redirect `/gallery` to `/gallery/`, an nginx rule is needed.

Create a `rewrites.conf` with the following:

```
rewrite ^/gallery?$ http://$host/gallery/ permanent;
```

Don't forget to restart nginx after both of these files have been added: `dokku nginx:build-config hm`

## MySQL

### MySQL Timezone Tables (Groupdate)

**Update: Looks like dokku-mysql has timezone information by default, so this shouldn't be necessary.**

In order to support groupdate, timezone tables must be created.

```bash
mysql_tzinfo_to_sql /usr/share/zoneinfo | mysql -u $OPENSHIFT_MYSQL_DB_USERNAME -p mysql
```

## Environment Variables

Various services require environment variables to operate. These variables are set via Dokku's `dokku config:set ` tool.

### Resumes

Resumes are stored locally in development and on AWS in production.

### E-mail

Currently, emails are queued via Sidekiq and then sent by Sparkpost's servers.

Create a Sparkpost API key with **Transmissions: Read/Write** and **Message Events: Read-only** permissions, limited to the production server's IP address. SMTP is _not_ required, as email is sent over the Sparkpost API rather than SMTP.

```bash
SPARKPOST_API_KEY=""
```

### Rollbar

Rollbar captures and notifies of errors in production, and requires a server-side access token.

```bash
ROLLBAR_ACCESS_TOKEN=""
```

### My MLH

My MLH provides us authentication & initial application information.

```bash
MLH_KEY=""
MLH_SECRET=""
```

### Skylight

Skylight provides detailed performance analytics for the app, if you chose to use it.

```bash
SKYLIGHT_AUTHENTICATION=""
```